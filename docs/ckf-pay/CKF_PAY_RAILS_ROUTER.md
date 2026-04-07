// server/routes/ckf-pay-rails-router.js — Aegis++++ FINAL (CommonJS)
'use strict';

const express = require('express');

const json8kb = express.json({
  limit: '8kb',
  strict: true,
  type: ['application/json', 'application/*+json']
});

function safeStr(x, max = 128) { return String(x || '').trim().slice(0, max); }
function safeInt(x, def = 0) { const n = Number(x); return Number.isFinite(n) ? Math.trunc(n) : def; }

function parseIsoMs(iso) {
  const ms = Date.parse(String(iso || ''));
  return Number.isFinite(ms) ? ms : 0;
}

function isIso3Currency(s) { return /^[A-Z]{3}$/.test(String(s || '')); }
function isRegionOk(s) { return /^[A-Za-z0-9_\-]{2,16}$/.test(String(s || '')); }
function isRefOk(s) { return /^[A-Za-z0-9_\-\.]{3,64}$/.test(String(s || '')); }

function createCkfPayRailsRouter({ ledger, railRegistry, rateLimitOr429, idemKey, checkAndRemember }) {
  if (!ledger || !railRegistry) throw new Error('missing_deps');

  // AEGIS++++: rails MUST be protected
  if (typeof rateLimitOr429 !== 'function' || typeof idemKey !== 'function' || typeof checkAndRemember !== 'function') {
    throw new Error('ckf_pay_rails_missing_security_helpers');
  }
  if (typeof ledger.writeIntentSnapshot !== 'function' || typeof ledger.getIntent !== 'function') {
    throw new Error('ckf_pay_rails_ledger_missing_intents');
  }

  // E-Card support required for Phase A
  if (typeof ledger.verifyEcardToken !== 'function' ||
      typeof ledger.markEcardTokenRedeemed !== 'function' ||
      typeof ledger.mintEcardToken !== 'function' ||
      typeof ledger.revokeActiveEcardToken !== 'function') {
    throw new Error('ckf_pay_rails_ledger_missing_ecard_tokens');
  }

  const r = express.Router();

  // -------------------------
  // CREATE INTENT
  // -------------------------
  r.post('/v1/ckf-pay/intent', json8kb, (req, res) => {
    res.setHeader('Cache-Control', 'no-store');

    const limited = rateLimitOr429(req, res, 'ckf_pay_intent');
    if (limited) return limited;

    // AEGIS++++: strict bounds
    const amount = safeInt(req.body?.amount, 0);
    const currency = safeStr(req.body?.currency, 3).toUpperCase();
    const region = safeStr(req.body?.region, 16);
    const merchantRef = safeStr(req.body?.merchantRef, 64);

    if (!(amount > 0 && amount <= 1_000_000_000)) return res.status(400).json({ ok: false, error: 'bad_amount' });
    if (!isIso3Currency(currency)) return res.status(400).json({ ok: false, error: 'bad_currency' });
    if (!isRegionOk(region)) return res.status(400).json({ ok: false, error: 'bad_region' });
    if (!isRefOk(merchantRef)) return res.status(400).json({ ok: false, error: 'bad_merchantRef' });

    const allowedRails = railRegistry.listEnabled();
    if (!Array.isArray(allowedRails) || allowedRails.length < 1) {
      return res.status(503).json({ ok: false, error: 'service_unavailable' });
    }

    const intentId = ledger.newIntentId();

    const idem = idemKey(req, 'ckf_pay_intent', intentId);
    const cr = checkAndRemember(idem, { ttlMs: 10 * 60 * 1000 });
    if (cr === null) return res.status(503).json({ ok: false, error: 'service_unavailable' });
    if (!cr) return res.status(409).json({ ok: false, error: 'replay_detected' });

    const intent = {
      intentId,
      createdAt: new Date().toISOString(),
      expiresAt: new Date(Date.now() + 15 * 60 * 1000).toISOString(),
      amount,
      currency,
      region,
      merchantRef,
      allowedRails,
      selectedRail: null,
      status: 'CREATED',
      provider: null,
      providerRef: null,
      risk: { policy: 'default', score: 0 }
    };

    try {
      ledger.writeIntentSnapshot(intent);
      ledger.writeEvent({
        intentId,
        type: 'intent.created',
        rail: allowedRails[0],
        provider: 'internal',
        summary: 'Payment intent created',
        meta: { amount, currency, region, merchantRef }
      });
    } catch (_e) {
      return res.status(503).json({ ok: false, error: 'service_unavailable' });
    }

    return res.status(201).json({ ok: true, intent });
  });

  // -------------------------
  // SELECT RAIL
  // -------------------------
  r.post('/v1/ckf-pay/intent/:id/select-rail', json8kb, (req, res) => {
    res.setHeader('Cache-Control', 'no-store');

    const limited = rateLimitOr429(req, res, 'ckf_pay_select_rail');
    if (limited) return limited;

    const intentId = safeStr(req.params?.id, 128);
    const rail = safeStr(req.body?.rail, 32);

    if (!intentId) return res.status(400).json({ ok: false, error: 'bad_intentId' });
    if (!rail) return res.status(400).json({ ok: false, error: 'bad_rail' });

    const idem = idemKey(req, 'ckf_pay_select_rail', `${intentId}:${rail}`);
    const cr = checkAndRemember(idem, { ttlMs: 10 * 60 * 1000 });
    if (cr === null) return res.status(503).json({ ok: false, error: 'service_unavailable' });
    if (!cr) return res.status(409).json({ ok: false, error: 'replay_detected' });

    const intent = ledger.getIntent(intentId);
    if (!intent) return res.status(404).json({ ok: false, error: 'intent_not_found' });

    const expMs = parseIsoMs(intent.expiresAt);
    if (!expMs || expMs <= Date.now()) {
      try {
        ledger.writeEvent({
          intentId,
          type: 'intent.expired',
          rail: intent.allowedRails?.[0] || 'partner_ecard_v1',
          provider: 'internal',
          summary: 'Intent expired'
        });
      } catch (_) {}
      return res.status(410).json({ ok: false, error: 'intent_expired' });
    }

    if (!Array.isArray(intent.allowedRails) || !intent.allowedRails.includes(rail)) {
      return res.status(403).json({ ok: false, error: 'rail_not_allowed' });
    }

    let adapter;
    try {
      adapter = railRegistry.get(rail);
    } catch (_e) {
      return res.status(403).json({ ok: false, error: 'rail_not_allowed' });
    }

    const updated = { ...intent, selectedRail: rail, status: 'RAIL_SELECTED' };

    try {
      ledger.writeIntentSnapshot(updated);
      ledger.writeEvent({
        intentId,
        type: 'rail.selected',
        rail,
        provider: 'internal',
        summary: `Rail selected: ${rail}`,
        meta: { amount: intent.amount, currency: intent.currency, region: intent.region, merchantRef: intent.merchantRef }
      });
    } catch (_e) {
      return res.status(503).json({ ok: false, error: 'service_unavailable' });
    }

    try {
      const out = adapter.create({ intent: updated });

      const status =
        (out && (out.action === 'redirect' || out.action === 'present_token')) ? 'AWAITING_USER' : updated.status;

      if (status !== updated.status) {
        try { ledger.writeIntentSnapshot({ ...updated, status }); } catch (_) {}
      }

      return res.json({ ok: true, intentId, rail, output: out });
    } catch (_e) {
      try {
        ledger.writeIntentSnapshot({ ...updated, status: 'FAILED' });
        ledger.writeEvent({
          intentId,
          type: 'intent.failed',
          rail,
          provider: 'internal',
          summary: 'Adapter create failed'
        });
      } catch (_) {}

      return res.status(502).json({ ok: false, error: 'adapter_failed' });
    }
  });

  // -------------------------
  // E-CARD V1: REDEEM
  // POST /v1/ckf-pay/ecard/redeem
  // body OR query: { intentId, shareToken, partnerRef }
  // -------------------------
  r.post('/v1/ckf-pay/ecard/redeem', json8kb, (req, res) => {
    res.setHeader('Cache-Control', 'no-store');

    const limited = rateLimitOr429(req, res, 'ckf_pay_ecard_redeem');
    if (limited) return limited;

    // Accept body (preferred) or query (deepLink fallback)
    const intentId = safeStr(req.body?.intentId || req.query?.i, 128);
    const shareToken = safeStr(req.body?.shareToken || req.query?.t, 256); // raw token never stored
    const partnerRef = safeStr(req.body?.partnerRef || req.query?.p, 64);

    if (!intentId) return res.status(400).json({ ok: false, error: 'bad_intentId' });
    if (!shareToken || shareToken.length < 16) return res.status(400).json({ ok: false, error: 'bad_shareToken' });
    if (!partnerRef || !isRefOk(partnerRef)) return res.status(400).json({ ok: false, error: 'bad_partnerRef' });

    const idem = idemKey(req, 'ckf_pay_ecard_redeem', `${intentId}`);
    const cr = checkAndRemember(idem, { ttlMs: 10 * 60 * 1000 });
    if (cr === null) return res.status(503).json({ ok: false, error: 'service_unavailable' });
    if (!cr) return res.status(409).json({ ok: false, error: 'replay_detected' });

    const intent = ledger.getIntent(intentId);
    if (!intent) return res.status(404).json({ ok: false, error: 'intent_not_found' });

    const expMs = parseIsoMs(intent.expiresAt);
    if (!expMs || expMs <= Date.now()) return res.status(410).json({ ok: false, error: 'intent_expired' });

    if (intent.selectedRail && intent.selectedRail !== 'partner_ecard_v1') {
      return res.status(409).json({ ok: false, error: 'intent_wrong_rail' });
    }
    if (!Array.isArray(intent.allowedRails) || !intent.allowedRails.includes('partner_ecard_v1')) {
      return res.status(403).json({ ok: false, error: 'rail_not_allowed' });
    }

    const v = ledger.verifyEcardToken({ intentId, tokenRaw: shareToken });
    if (!v.ok) return res.status(403).json({ ok: false, error: v.error });

    try {
      ledger.writeEvent({
        intentId,
        type: 'provider.authorized',
        rail: 'partner_ecard_v1',
        provider: 'partner_ecard_v1',
        providerRef: null,
        summary: 'Partner E-Card V1 authorized',
        meta: { partnerRef, tokenHash: String(v.tokenHash).slice(0, 16) }
      });

      ledger.writeEvent({
        intentId,
        type: 'settlement.confirmed',
        rail: 'partner_ecard_v1',
        provider: 'partner_ecard_v1',
        providerRef: null,
        summary: 'Partner E-Card V1 settled',
        meta: { partnerRef }
      });

      ledger.markEcardTokenRedeemed({ intentId, tokenHash: v.tokenHash });

      const settled = {
        ...intent,
        selectedRail: 'partner_ecard_v1',
        status: 'SETTLED',
        provider: 'partner_ecard_v1',
        providerRef: partnerRef
      };
      ledger.writeIntentSnapshot(settled);

      return res.json({ ok: true, intentId, status: 'SETTLED' });
    } catch (_e) {
      try {
        ledger.writeEvent({
          intentId,
          type: 'intent.failed',
          rail: 'partner_ecard_v1',
          provider: 'internal',
          summary: 'Redeem failed'
        });
      } catch (_) {}
      return res.status(503).json({ ok: false, error: 'service_unavailable' });
    }
  });

  // -------------------------
  // E-CARD V1: ROTATE SHARE TOKEN
  // POST /v1/ckf-pay/ecard/:id/rotate-share
  // -------------------------
  r.post('/v1/ckf-pay/ecard/:id/rotate-share', json8kb, (req, res) => {
    res.setHeader('Cache-Control', 'no-store');

    const limited = rateLimitOr429(req, res, 'ckf_pay_ecard_rotate');
    if (limited) return limited;

    const intentId = safeStr(req.params?.id, 128);
    if (!intentId) return res.status(400).json({ ok: false, error: 'bad_intentId' });

    const idem = idemKey(req, 'ckf_pay_ecard_rotate', intentId);
    const cr = checkAndRemember(idem, { ttlMs: 10 * 60 * 1000 });
    if (cr === null) return res.status(503).json({ ok: false, error: 'service_unavailable' });
    if (!cr) return res.status(409).json({ ok: false, error: 'replay_detected' });

    const intent = ledger.getIntent(intentId);
    if (!intent) return res.status(404).json({ ok: false, error: 'intent_not_found' });

    const expMs = parseIsoMs(intent.expiresAt);
    if (!expMs || expMs <= Date.now()) return res.status(410).json({ ok: false, error: 'intent_expired' });

    if (!Array.isArray(intent.allowedRails) || !intent.allowedRails.includes('partner_ecard_v1')) {
      return res.status(403).json({ ok: false, error: 'rail_not_allowed' });
    }

    try {
      ledger.revokeActiveEcardToken(intentId, 'rotate');
      const { tokenRaw, tokenHash } = ledger.mintEcardToken(intentId);

      ledger.writeEvent({
        intentId,
        type: 'user.presented_qr',
        rail: 'partner_ecard_v1',
        provider: 'internal',
        summary: 'Partner E-Card V1 token rotated',
        meta: { tokenHash: String(tokenHash).slice(0, 16) }
      });

      // DeepLink carries intent + token (allows QR flow without body)
      return res.json({
        ok: true,
        intentId,
        rail: 'partner_ecard_v1',
        shareToken: tokenRaw,
        deepLink: `/pay/ecard/redeem?i=${encodeURIComponent(intentId)}&t=${encodeURIComponent(tokenRaw)}`
      });
    } catch (_e) {
      return res.status(503).json({ ok: false, error: 'service_unavailable' });
    }
  });

  // -------------------------
  // READ-ONLY
  // -------------------------
  r.get('/v1/ckf-pay/rails/enabled', (_req, res) => {
    res.setHeader('Cache-Control', 'no-store');
    return res.json({ ok: true, rails: railRegistry.listEnabled() });
  });

  r.get('/v1/ckf-pay/events/latest', (req, res) => {
    res.setHeader('Cache-Control', 'no-store');
    const limit = safeInt(req.query?.limit, 50);
    const events = ledger.readLatestEvents({ limit });
    return res.json({ ok: true, events });
  });

  r.get('/v1/ckf-pay/intent/:id', (req, res) => {
    res.setHeader('Cache-Control', 'no-store');
    const intentId = safeStr(req.params?.id, 128);
    if (!intentId) return res.status(400).json({ ok: false, error: 'bad_intentId' });

    const intent = ledger.getIntent(intentId);
    if (!intent) return res.status(404).json({ ok: false, error: 'intent_not_found' });

    return res.json({ ok: true, intent });
  });

  return r;
}

module.exports = { createCkfPayRailsRouter };

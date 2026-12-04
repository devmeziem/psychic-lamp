# TikTok Mini Games Port Plan

Source docs (verified Oct 2026):
- Technical overview: https://developers.tiktok.com/docs/en/mini-games-technical-overview
- In-app ads (rewarded): https://developers.tiktok.com/docs/en/mini-games-sdk-iaa
- Integration workflow: https://developers.tiktok.com/docs/en/mini-games-landing

## Key platform facts
- Mini games ship as a code package built with Cocos Creator, LayaAir, or Unity. Plain HTML builds are NOT accepted.
- The TikTok app hosts the runtime: rendering, audio, input, network go through it.
- Test with DevTool (real-device preview, logs, code pre-check) before upload/review.

## Rewarded ads
const ad = TTMinis.game.createRewardedVideoAd({ adUnitId: '<your-unit-id>' });
ad.onClose((res) => { if (res && (res.isEnded || res.isEnded === undefined)) grantReward(); });
ad.onError((err) => fallback());
ad.show().catch(() => ad.load().then(() => ad.show()));

## Port checklist
1. Create a LayaAir (recommended for 2D canvas) project; copy game loop, physics and entity logic from index.html nearly 1:1.
2. Replace DOM UI with LayaAir UI components (HUD chips, bottom bar, panels).
3. Replace localStorage with the TikTok storage API.
4. Replace WebAudio beeps with TikTok audio APIs or bundled sfx.
5. Swap the simulated ad in the game-over screen for the rewarded-ad snippet above.
6. Respect vertical safe zones: TikTok UI covers the right edge and bottom caption strip; keep interactive elements centered (already the case in this design).
7. Register a developer account, complete business verification, create the mini game, fill the store listing, then upload the code package via DevTool for review.

## Distribution note (Nigeria)
Developer registration is global; the game distributes cross-border to live Mini Games markets (US, Japan, Indonesia, SEA). Ad revenue comes from those markets via Pangle.

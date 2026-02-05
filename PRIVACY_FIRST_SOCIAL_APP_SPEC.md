# Privacy-First Social App (Instagram-Style) — Product Spec

## 1) Product Vision
Build a creator-first, privacy-first social app inspired by Instagram, but designed to **prevent stalking and abuse** while still enabling rich social discovery.

## 2) Core Principles
- **Consent-first visibility:** no hidden access to private content.
- **Granular sharing controls:** each post/story/reel can target specific audiences.
- **Safety by default:** anti-harassment and anti-scraping guardrails are built in.
- **Transparency:** users always know who can view their content.

## 3) MVP Features

### Identity & Accounts
- Email/social sign-up with optional 2FA.
- Public or private profiles.
- Verified profile indicators (optional post-MVP).

### Feed & Content
- Photo/video posts with captions, hashtags, and location tags.
- Stories that expire after 24 hours.
- Reels-style short video feed.
- Like/comment/share (with per-post restrictions).

### Privacy Controls (Differentiator)
- Audience picker per post: Public, Followers, Close Friends, Custom Lists.
- Story forwarding and resharing controls.
- “Profile visibility map” showing exactly what non-followers/followers can see.
- Hidden keywords + comment filters.
- DM permissions by trust level (Everyone, Followers, Mutuals only).

### Safety Controls
- Block, restrict, mute, and report workflows.
- Rate limiting for profile views/follow requests/messages.
- Bot/scraping detection and suspicious-session alerts.
- Privacy mode for minors (strict defaults).

## 4) “Unique but Safe” Features
- **Consent-based Anonymous Reactions:** anonymous reactions allowed only if creator enables it.
- **Time-Windowed Posts:** content visible only during selected windows (e.g., weekends).
- **Circle Stories:** multiple close-friends groups for targeted stories.
- **Trust Gated DMs:** message requests unlocked gradually based on account health.
- **Privacy Replay:** timeline of privacy changes and who gained/lost access categories.

## 5) User Roles
- **Viewer:** can consume and interact based on permissions.
- **Creator:** publishes content, manages audience and moderation.
- **Moderator/Admin:** handles reports, trust policies, and abuse cases.

## 6) Suggested Tech Stack
- **Frontend:** Next.js + TypeScript + Tailwind CSS.
- **Backend API:** Node.js (NestJS or Next API routes).
- **Database:** PostgreSQL.
- **Media Storage:** S3-compatible object storage + CDN.
- **Realtime:** WebSockets for notifications/chat.
- **Search:** Algolia/OpenSearch for users and hashtags.
- **Auth:** Auth.js / Firebase Auth / Supabase Auth (one provider to start).

## 7) Data Model (High-Level)
- `users` (id, handle, bio, visibility, trust_score, created_at)
- `follows` (follower_id, followee_id, status)
- `posts` (id, user_id, media_type, caption, audience_policy, created_at)
- `stories` (id, user_id, expires_at, audience_policy)
- `comments` (id, post_id, user_id, body, visibility)
- `reactions` (id, target_type, target_id, user_id, type, is_anonymous)
- `blocks` (blocker_id, blocked_id)
- `reports` (id, reporter_id, target_type, target_id, reason, status)
- `audit_privacy_events` (id, user_id, event_type, metadata, created_at)

## 8) Privacy & Compliance Checklist
- No feature that bypasses private profile settings.
- GDPR/CCPA data export + delete flows.
- Consent logging for sensitive interactions.
- Abuse response SLAs and moderation tooling.
- Parental safety controls where required.

## 9) 6-Week MVP Roadmap
- **Week 1:** Auth, profiles, follow graph, basic DB schema.
- **Week 2:** Posts + feed + media upload pipeline.
- **Week 3:** Stories + audience controls + privacy map v1.
- **Week 4:** Comments/likes + moderation basics.
- **Week 5:** DMs + trust gating + rate limits.
- **Week 6:** Hardening, analytics, QA, launch checklist.

## 10) Success Metrics
- Daily active users / weekly active users.
- Creator retention (D7, D30).
- Abuse report rate and resolution time.
- Private-content leakage incidents (target: zero).
- DM acceptance rate and spam-block effectiveness.

## 11) Non-Goals
- Private account bypassing.
- Hidden tracking tools.
- Location stalking features.

---

If desired, this can be expanded next into:
1) API endpoint list,
2) ER diagram,
3) full UI wireframe plan,
4) launch-ready engineering tickets.

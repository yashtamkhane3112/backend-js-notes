---
name: aggregation
version: 1.0
variant: neutral
stack: any (target set by {{TARGET_STACK}})
category: aggregation
depends_on: [user/user-model-neutral-v1.md]
source_videos: [19, 20, 21]
placeholders: [TARGET_STACK]
status: reviewed
last_reviewed: 2026-12-17
---

# MongoDB aggregation pattern: stack-neutral prompt

Copy everything below the line into any AI. Set {{TARGET_STACK}} (for example "Python + FastAPI + PostgreSQL" or "Java + Spring Boot + MySQL").

---

You are a senior backend engineer working in {{TARGET_STACK}}. Implement the pattern below using that stack's normal tools and conventions. The behaviour and rules are fixed; the syntax is yours to choose.

## Pattern in one paragraph
Read-side aggregation answers questions that span related collections: how many subscribers a channel has, a channel's public profile with counts and a "viewer already subscribed" flag, and a user's watch history with each video's owner details. An ordered pipeline filters, joins (`$lookup`-equivalent), derives counts/flags, and projects only what the client needs — keeping credentials out of replies.

## Components and their responsibilities
| Component | Responsibility | Typical home in {{TARGET_STACK}} |
|---|---|---|
| Identity middleware | Verifies the access token and attaches the viewer | Guard on profile/history routes |
| User store | Holds users; `watchHistory` is a list of watched video ids | User model/repository |
| Subscription store | One row per subscribe: `subscriber` + `channel` (both users) | Subscription model/repository |
| Video store | Videos with an `owner` reference to a user | Video model/repository |
| Profile pipeline | Filter user → join subscribers/subscribed-to → count → flag → project | Repository/aggregation service |
| History pipeline | Filter viewer → join videos → for each video join owner (slim) → unwrap | Repository/aggregation service |
| Projection | Select only safe fields; never password/token material | Query builder / serializer |

## Data contract
Entities: user (id, fullName, username, email, avatar, coverImage, watchHistory), subscription (id, subscriber, channel), video (id, owner, ...). Output: safe user/video fields only; counts and booleans derived at query time.

## Flow (numbered, in order)
Channel profile (viewer-relative, needs authenticated viewer):
1. Require a verified viewer (attach `viewerId`).
2. Find the channel user by username (case-insensitive); not found → client error.
3. Count subscription rows where `channel == channelId` → subscribersCount.
4. Count subscription rows where `subscriber == channelId` → channelsSubscribedToCount.
5. Set isSubscribed = true if `viewerId` is present among the channel's subscriber rows.
6. Return safe channel fields plus the three computed values; exclude credentials.

Watch history (viewer's own history):
7. Require a verified viewer; find the viewer by id.
8. Join the videos whose ids are in `viewer.watchHistory`.
9. For each video, join its `owner` user and keep only safe owner fields (name, username, avatar).
10. Return the list of videos with slim owner objects; no user-level secrets.

## Rules (each with its reason)
1. Identity always comes from the verified token (`viewerId`), never from a client-supplied id. Reason: prevents viewers checking subscription status as another user.
2. To count a channel's subscribers, filter on `channel`, not `subscriber` — they are opposite roles though both reference users. Reason: the two most-asked questions are answered by different filters.
3. Join, don't embed: fetch related rows via the subscription/video stores instead of storing growing arrays on the user doc. Reason: unbounded arrays become slow and size-limited (millions of subscribers).
4. Project only fields the client needs; never credentials. Reason: small payloads, no leaks.
5. The pipeline result is a list; when expecting one channel, take the first element. Reason: the query API returns collections, not singular docs.

## How this was done in the original stack (for reference only)
Node, Express, Mongoose: `GET /c/:username` with `verifyJWT` → `User.aggregate([$match username, $lookup from subscriptions (channel → subscribers), $lookup from subscriptions (subscriber → subscribedTo), $addFields counts + isSubscribed ($cond/$in), $project safe fields])` → `channel[0]`, 404 if empty. `GET /history` with `verifyJWT` → `User.aggregate([$match {_id: new ObjectId(viewerId)}, $lookup from videos (watchHistory → watchHistory) with nested pipeline: $lookup from users (owner → _id), project fullName/username/avatar, $addFields {owner: $first}])` → `user[0].watchHistory`. Map each piece to {{TARGET_STACK}} and say where there is no equal (e.g. nested join in one query vs multiple queries).

## Acceptance checks (behaviour, not syntax)
| Request or action | Expected result |
|---|---|
| Valid channel profile (authenticated) | Safe channel fields + subscribersCount + channelsSubscribedToCount + isSubscribed; no credentials |
| Unknown channel | Client error; nothing revealed |
| isSubscribed true when viewer subscribed; false otherwise | Correct boolean per viewer |
| Watch history (authenticated) | List of watched videos, each with slim owner (name/username/avatar) |
| Watch history empty | Empty list, no error |
| Any profile/history route without a valid token | Client error |

## Forbidden shortcuts
- Letting the client supply the viewer/channel id to impersonate another user.
- Filtering subscribers on the wrong field (subscriber vs channel).
- Embedding unbounded subscriber arrays on a user document.
- Returning password or token material in any reply.
- Treating a raw string id as a native ObjectId in a single-query join (stacks that require explicit casting).

## Limitations (honest)
- Watch history returns the whole list; paginate for very large histories (upgrade).
- Write-side actions (toggle subscription) are not part of this pattern.
- Email format and password-strength rules are deliberate later additions.

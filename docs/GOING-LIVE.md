# Sphinx Live: Going live with the viewer

Dec 17, 2026 · Kenneth Basnight

*Exported from the working doc. The [Sphinx Live repository](https://github.com/Basnight59/Sphinx-Live) holds this copy for the dev team.*

## Purpose and where things stand

The viewer page is built and public; going live needs four things the page does not have yet: a streaming provider account, an encoder setup, the provider’s public player address on the page, and a tested runbook. This guide takes the dev team through all four.

**Live today**

- Site: [basnight59.github.io/Sphinx-Live](https://basnight59.github.io/Sphinx-Live/), served by GitHub Pages from the `main` branch of [Basnight59/Sphinx-Live](https://github.com/Basnight59/Sphinx-Live).
- Viewer: the **Live** page (`#live`) shows an OFF AIR screen that plays the Challenge briefing video, the session title, a council board (five model cards plus Human at the Gate), questions for the host and a privacy note.
- Wiring: one constant, `STREAM_EMBED`, near the bottom of `index.html`. Empty means off air. A public `https://` player address switches the badge to LIVE and shows a Play button.
- Privacy design: the player iframe is created only when a viewer presses Play. Until then the page makes no request to any video service.

**In scope:** one live broadcast at a time, watched on the Sphinx Live page, recorded and archived.

**Out of scope for this phase:** paid access, logins, a custom chat server, and live updates to the council board from code.

## How the connection stack fits together

Six parts carry a session from the host’s desk to a viewer’s screen, and only the first three ever touch the stream key.

![The stream key stays on the private side; viewers only see a public player](connection-stack.png)

The encoder sends video to the provider over RTMPS using the stream key. The provider gives back a public player address, which is the only thing that goes on the page. Questions travel back to the host through the provider’s chat or a form, and are read aloud.

## Decisions before work starts

The founder makes five decisions before the team starts; the streaming provider is the one that shapes everything else.

| Decision | Options | Recommendation |
| --- | --- | --- |
| Streaming provider | Cloudflare Stream, or YouTube Live | Cloudflare Stream: one permanent player address per live input, and embedding can be limited to Sphinx sites |
| Questions channel | Provider chat (YouTube only), or the Sphinx Global contact form | Contact form for the pilot: no viewer accounts, and questions stay with Sphinx |
| Public web address | basnight59.github.io/Sphinx-Live, or sphinxglobalenterprisescorp.com/live | Keep the github.io address for the pilot; move after the first sessions |
| Recording retention | Provider only, or provider plus a Sphinx-held master copy | Both: the master copy is dated and fingerprinted |
| Who holds provider admin | Founder only, or founder plus one named engineer | Founder plus one, each with two-step sign-in |

**How the two providers differ for this page**

- **Cloudflare Stream.** A live input’s player address stays the same from session to session. When nothing is broadcasting, the player shows that the stream has not started ([Cloudflare: watch a live stream](https://developers.cloudflare.com/stream/stream-live/watch-live-stream/)). That fits the page’s OFF AIR design. Each live input also has an allowed-origins setting, used here to keep the player on Sphinx pages. It has no audience chat, so questions need the form. It is paid by usage; check current pricing before signing up.
- **YouTube Live.** Free, with chat built in. Each broadcast is a new video with its own address, so `STREAM_EMBED` changes every session. A channel-wide `embed/live_stream?channel=` address exists, but YouTube does not document it and it is reported as unreliable ([Upstream](https://upstream.so/blog/embed-live-stream-on-website/)). Embedding live streams also requires the channel to qualify for YouTube’s advanced features. Viewers who press Play load a Google-hosted player.

## Implementation steps

The work takes ten steps in four stages. They are written for Cloudflare Stream, the recommended provider; the YouTube differences are noted where they apply.

### Stage 1: Provider account

1. Turn on Stream in the Sphinx Global Cloudflare account, signed in with two-step sign-in.
2. Create one live input under **Stream › Live inputs**, named `sphinx-live-main`, with recording set to automatic. Write down two values: the **live input ID** and the account’s **customer code**. Both are public and safe to put in code.
3. Copy the input’s **RTMPS address and stream key** straight into the team password manager. The key never goes in a chat, an email, a ticket or the repository.
4. Set the input’s **allowed origins** to `basnight59.github.io`. Add the Sphinx Global domain later if Sphinx Live moves there.

### Stage 2: Encoder

5. Install OBS Studio on the host’s computer. Under **Settings › Stream**, choose Custom, then paste the RTMPS address and the key from the password manager.
6. Build four scenes:
   - **Council:** the five AI windows tiled, plus the Human at the Gate panel.
   - **Host:** the camera, full frame.
   - **Source record:** a browser window showing the primary source being checked.
   - **Starting soon:** a still slate with the Sphinx emblem.
7. Use the provider’s recommended encoder settings for resolution, bitrate and keyframes. Run one private test broadcast and watch it through the provider’s own preview.

### Stage 3: The page

8. Make one code change before the first session. Today any address in `STREAM_EMBED` turns the badge to LIVE. A Cloudflare address never changes, so the page needs a separate on-air switch:

```javascript
const STREAM_EMBED = 'https://customer-<CODE>.cloudflarestream.com/<LIVE_INPUT_ID>/iframe?autoplay=true';
const ON_AIR = false; // true at go-live, back to false after sign-off
// in the viewer function, replace the first test with:
if (!ON_AIR || !/^https:\/\//.test(STREAM_EMBED)) return;
```

9. Update the page’s words to match the decisions:
   - Change “questions are taken in the player’s chat” to point to the question form, if the provider is Cloudflare.
   - Keep “Captions on” only once live captions are confirmed on the chosen provider. Otherwise change it to “Captioned recording to follow”.
   - Put the session’s date and time (ET) and its title on the Schedule section, and set `SESSION_TITLE`.

Every page change goes on a branch with a pull request. The founder approves it before it is merged into `main`. GitHub Pages republishes within one or two minutes of the merge.

**If the provider is YouTube:** step 8 is not needed. Instead, paste the new broadcast’s embed address (`https://www.youtube-nocookie.com/embed/<VIDEO_ID>`) into `STREAM_EMBED` before each session, and clear it afterwards.

### Stage 4: The record

10. After each session, download the master recording from the provider. Fingerprint it, store it on Sphinx’s encrypted storage with its date, and log the fingerprint in the session log:

```bash
shasum -a 256 "2027-01-XX Session 1 master.mp4"
```

## Security rules

The stream key is the one secret in this stack: whoever holds it can broadcast as Sphinx Live. The rules below protect it and the repository.

- **Where the key may live:** the provider account, the host’s OBS, and the team password manager. Nowhere else.
- **Never in the repository.** The repository is public. Any address in `index.html` is visible to everyone, which is fine for the player address and never for the key.
- **If the key leaks, act at once.** Regenerate it in the provider account, then update OBS. Note the date in the session log.
- **Accounts:** the provider and GitHub accounts use two-step sign-in. The founder plus one named engineer hold admin; nobody shares a login.
- **Repository:** protect `main` so changes arrive only through an approved pull request. The founder is the approver.
- **Embedding:** allowed origins stay limited to the Sphinx pages, so the player cannot be put on other sites.

## Privacy page updates

Three statements on the page stop being fully true once a player is connected, so they change in the same pull request that sets the live address.

| Where | Says today | Change to |
| --- | --- | --- |
| Your data page | This prototype sends no answers to Sphinx or AI providers. | Keep it, and add: “Pressing Play loads a player from \[provider\]. Its own privacy policy applies to what it collects.” |
| README, “How it handles data” | There are no trackers, analytics or outside scripts. | Add: “except the video player, which loads only after a viewer presses Play.” |
| Viewer, “Your privacy” card | The player loads only when you press Play. | Keep it, and name the provider. |

If questions use the contact form, the corporate privacy policy at sphinxglobalenterprisescorp.com/privacy must cover question data: what is kept, for how long, and who reads it.

## Test checklist and go-live runbook

No session is announced until the dress rehearsal passes every check below.

### Dress rehearsal (at least 3 days before)

- [ ] Private test broadcast plays on the live page in Chrome, Safari and Firefox, and on one phone
- [ ] Before Play is pressed, the browser’s network panel shows no request to the provider
- [ ] Badge reads LIVE with `ON_AIR` true, and OFF AIR with it false
- [ ] The player refuses to load on a page outside the allowed origins
- [ ] All four OBS scenes switch cleanly; audio is clear with no echo
- [ ] A test question arrives through the chosen channel and is read aloud
- [ ] The recording appears in the provider account and downloads
- [ ] The master copy’s SHA-256 fingerprint is logged

### Session day

1. **T-24 hours:** Schedule section shows date, time and title; announcement sent to the join list.
2. **T-60 minutes:** OBS open on the Starting soon scene. Stream key loaded from the password manager. Internet connection tested.
3. **T-15 minutes:** start the broadcast on the Starting soon scene. Merge the pull request that sets `ON_AIR` to true. Check the live page loads.
4. **On air:** the host runs the session. One team member watches the public page and the questions channel.
5. **Sign-off:** end the broadcast. Merge the pull request that sets `ON_AIR` back to false. Check the page shows OFF AIR.
6. **Same day:** download the master, fingerprint it, store it, and log the session (date, title, fingerprint, any problems).

## Later phases and owners

The pilot needs only the steps above; these come after the first sessions.

| Phase | What it adds | Owner |
| --- | --- | --- |
| Own web address | Serve Sphinx Live at sphinxglobalenterprisescorp.com/live; update the links on both sites and the allowed origins | Dev team, after founder decision |
| Recordings library | Publish captioned recordings with their dates and fingerprints on the Library section | Dev team |
| Live council board | Fill the five model cards from the host’s console during a session, instead of showing them only on video | Dev team, needs a small backend |
| Phone menu | Replace the menu that wraps on phones with a collapsible one | Dev team |
| Correctional and offline use | A recordings-only version for facility intranets with no outside connection | Founder and partner facility |

**Owners for the pilot:** the founder approves decisions and pull requests and hosts the sessions. One named engineer runs Stages 1 to 4 and the session-day runbook.

## Sources

- [Cloudflare Stream: watch a live stream](https://developers.cloudflare.com/stream/stream-live/watch-live-stream/)
- [Cloudflare Stream: get started](https://developers.cloudflare.com/stream/get-started/)
- [Cloudflare Stream: use the Stream player](https://developers.cloudflare.com/stream/viewing-videos/using-the-stream-player/)
- [Upstream: embedding a live stream on a website](https://upstream.so/blog/embed-live-stream-on-website/)
- [Sphinx-Live repository](https://github.com/Basnight59/Sphinx-Live)

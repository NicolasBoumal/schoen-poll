# Schoen Poll Overview

Schoen Poll is a static, Firebase-backed live polling system for lectures or presentations. Participants use a clicker page, an admin controls the poll from a remote page, and a separate results page renders live vote bubbles for projection, OBS, or embedding in a slide deck.

## Main Pages

- `index.html`: Participant clicker. Users sign in anonymously, listen to `state/live`, and submit or remove one answer per question.
- `clicker.html`: Alias that redirects to `index.html`.
- `admin.html`: Admin remote. Google-authenticated admins launch questions, close or reopen voting, reveal or hide results, show the QR code, add private history labels, simulate votes, adjust result bubble size, and select a results-page style. It listens to `state/live`, `state/display`, `questions/{questionId}`, and `questions/{questionId}/answers`. The answers listener is retained while the same question is open or closed, and cleared on completion or logout so reactivation subscribes afresh. Listener errors also clear the subscription tracking.
- `remote.html`: Alias that redirects to `admin.html`.
- `results.html`: Projector/overlay page. It loads D3, `schoen-poll.js`, and `schoen-poll.css` to render live results. It listens to `state/live`, `state/display`, and `questions/{questionId}/answers`.
- `history.html`: Admin-only history page. It reads past questions, computes or reuses cached tallies, renders stacked result bars, lets admins edit private question labels, and can recalculate results or delete all questions from a given day. It reads `state/live`, `questions`, and each relevant `questions/{questionId}/answers` subcollection, but does not use live listeners.

## Shared Files

- `config.js`: Firebase config, clicker URL used for the QR code, result bubble colors, preset answer-option buttons, and named results-page styles. The clicker URL defaults to this module's directory via `import.meta.url`, so embedded results still point to the poll installation; it can be replaced with an explicit URL. Each results style defines its background and label appearance; the first style is the fallback.
- `adminauth.js`: Shared Google admin authentication helper. It checks admin status by attempting to read the admin-only `state/display` document.
- `schoen-poll.js`: Results overlay logic. It listens to Firestore state and answers, then renders a D3 force simulation of answer bubbles.
- `schoen-poll.css`: Styling for the results overlay, labels, QR modal, and unobtrusive login button.
- `README.md`: Setup and Firebase rules documentation.

## Firestore Shape

- `state/live`
  - `active_question_id`: id of the current question document.
  - `status`: usually `open`, `closed`, or `complete`.
  - `options`: array of answer labels for the current question.
  - `colorClickers`: optional admin-controlled boolean. When true, participant clickers color their page background according to the selected answer.
- `state/display`
  - `reveal`: whether the results overlay is visible.
  - `showQR`: whether the QR code is visible.
  - `bubbleSize`: optional multiplier for result bubbles.
  - `resultStyleId`: id of a style from `resultStyles` in `config.js`. A missing or unknown id selects the first configured style.
- `questions/{questionId}`
  - `timestamp`: creation timestamp.
  - `label`: optional private admin-facing label for history and recall.
  - `options`: answer labels for that question.
  - `finalTallies`: cached result object, when available.
  - `totalVotes`: cached total vote count, when available.
- `questions/{questionId}/answers/{userId}`
  - `choice`: selected answer label.
  - `timestamp`: server timestamp.

## Runtime Flow

1. The admin opens `admin.html` and signs in with Google.
2. `adminauth.js` verifies admin access by reading `state/display`.
3. The admin launches a question from preset options or custom comma-separated options.
4. `admin.html` creates a document in `questions`, then writes the active question to `state/live`.
5. Participants open `index.html`, sign in anonymously, listen to `state/live`, and see the active options.
6. Each participant writes their answer to `questions/{questionId}/answers/{userId}`.
7. `admin.html` listens to those answers for the live doughnut chart and vote count.
8. `results.html` listens to `state/live`, `state/display`, and answers. It applies the selected results style live, and when `reveal` is true, it shows D3 bubbles grouped by option.
9. Revealing answers only changes their visibility. When the admin finishes a question, one batch clears its cached tallies, sets `state/live.status` to `complete`, and resets `state/display.reveal` to false. Reopening or reactivating also clears cached tallies.
10. `history.html` later reads questions and answers from the server, caches tallies (including zero votes) for questions that are no longer live, and displays grouped history by day. Each day's **Recalculate results** button bypasses its cached tallies and replaces them with a fresh count of the answers. Questions with zero votes have no result card, but their day remains available for recalculation and deletion.

## Notes

- This is designed to be hosted as static files, for example through GitHub Pages. Icon and manifest paths are relative, so they work at the domain root or under any repository name or subdirectory.
- Firebase Authentication must allow Google sign-in for admins and anonymous sign-in for participants.
- Firestore rules are central to the design: public read access is only for `state/live`, participants can only read/write their own answer documents, and admin-only pages rely on admin access to protected documents.
- The documented rules do not enforce poll closure on answer writes. Late changes can still make cached history stale; use **Recalculate results** for the affected day. History is a snapshot and does not refresh automatically.
- Keeping closure enforcement in the clicker UI is an intentional tradeoff for normal operation. In principle, Firestore rules could require that a participant's answer belongs to the active question and that its status is `open`, by reading `state/live` with `get()`. Applying this check to answer creation, updates, and deletion would incur one additional document read for each such action from each clicker, including rejected attempts that reach this check. The clicker's existing listener does not eliminate this rules read. That extra read cost is not worth it for normal operation; do not routinely recommend tightening these rules unless requirements change.
- The same `colors` palette from `config.js` is used by the results bubbles, the admin chart, history bars, and optional colored clicker backgrounds.
- The student clicker uses Firestore over XHR (`useFetchStreams: false`, commit `571b3da`) to keep live questions responsive on devices running older WebKit versions. [WebKit bug 322545](https://bugs.webkit.org/show_bug.cgi?id=322545) can delay an update until more data arrives. After reports of lag from students using iPhones, the lecturer reproduced the delay on iPadOS 27.2.1 and confirmed that the change eliminated it on the same iPad before any OS update. We use XHR for all clickers to avoid browser detection. The clicker receives little data, so we expect the extra memory cost to be small.
- The remote and results display retain Firestore's default settings. On iPadOS 27.2.1 the results display sometimes lagged by one update in both Safari and Chrome. After updating the same iPad to 27.3.1, the lecturer reported that the lag appeared to be gone in Safari without any change to the results code. Chrome and the Annotate overlay still need separate confirmation after the update.
- Clickers highlight votes immediately and ignore additional taps until the write is confirmed. A pending message appears only after one second ("Sending…", or "Waiting for connection…" while offline). Before sending a write, the clicker waits for its initial answer read so a rejected change can restore the confirmed selection without consuming a click, even if the participant tapped before that read finished. A failed initial read is retried on the next tap; normal voting adds no Firestore reads. An unsent vote waiting on that read is discarded if the question changes or is no longer open. Pending writes and slow answer-restoration reads cannot overwrite a newer question's UI; display-setting updates also preserve the pending state.
- When the clicker becomes visible again, returns from the browser's back/forward cache, or comes online while visible, it restarts the Firestore network connection so its live listener can resynchronize. Overlapping recovery events share one restart, and a terminated listener is reattached. There is no polling or separate wake-up state fetch that could overwrite a newer live snapshot with stale data. Reconnecting can incur normal listener reads; it does not add a read to each vote.
- Results styles in `config.js` control `backgroundColor`, `labelColor`, `labelSize`, `labelOutlineColor`, and `labelOutlineWidth`. Bubble size remains a separate live slider setting in `state/display`.
- `results.html` is intentionally usable as an overlay source, including in OBS or embedded in presentation tooling.
- The results chart observes its own size and updates label positions and bubble force targets when resized, preserving existing votes and counts. Resizing runs locally and does not add Firestore reads.

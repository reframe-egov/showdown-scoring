# Hackathon showdown scoring

Judges score teams on their phones; the main screen shows a live leaderboard. No login for judges or the main screen. Only the organiser signs in (Google) to use Setup.

- Judges: `https://<user>.github.io/<repo>/#judge`
- Main screen: `https://<user>.github.io/<repo>/#screen`
- Setup (organiser): `https://<user>.github.io/<repo>/#setup`

## Criteria (score 1–4 each; total = sum of score ÷ 4 × weight)

| Criterion | Weight |
|---|---|
| Innovation & creative thinking | 25% |
| Problem fit | 30% |
| Working, complete solution | 25% |
| Technical soundness, security & privacy | 20% |

## One-time setup (about 10 minutes)

1. **Firebase project** – console.firebase.google.com → Add project (Analytics off is fine).
2. **Firestore** – Build → Firestore Database → Create database (production mode, region `asia-south1`).
3. **Rules** – Firestore → Rules: paste `firestore.rules`, the organiser email (karthikeyan.gopinathan@egovernments.org) is already filled in, Publish.
4. **Google sign-in** – Build → Authentication → Get started → Sign-in method → Google → Enable.
5. **Web app config** – Project settings → Your apps → Web (`</>`) → register → copy the config values into `firebase-config.js`.
6. **Authorised domain** – Authentication → Settings → Authorised domains → add `<user>.github.io`.
7. **GitHub Pages** – push these files to a repo → Settings → Pages → Deploy from branch `main`, folder `/ (root)`.

Then open `#setup`, sign in, paste the team names (one per line), and test from a phone.

## Notes

- Anyone with the judge link can submit a score under any name. Share it only with judges.
- To clear test scores: delete the documents in the `scores` collection in the Firebase console.

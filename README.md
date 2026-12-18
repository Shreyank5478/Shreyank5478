# Hi, I’m Shreyank 👋

I’m a final-year Computer Science and Design student at SVIT, Vasad, graduating in 2027. I’m looking for internships and junior roles in software development, machine learning, testing or automation.

[Portfolio and project walkthroughs](https://shreyank-parmar.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/shreyank7836/)

## [ISL Connect](https://github.com/ISL-Connect/isl-gesture-recognition) · [Try the app](https://sign-language-learner-de.web.app/)

`Python` `MediaPipe` `scikit-learn` `Flask` `React` `TypeScript`

You could hold a sign still and watch the prediction switch between two letters. That made it hard to tell whether you were getting the sign right. We smoothed predictions across frames and made the app wait when the top two scores were too close.

I did most of the development on this team project, from hand tracking and model training to the Flask API and practice screen. I also built Challenge Mode so learners could pick a target and practise it with their webcam.

[Training code](https://github.com/ISL-Connect/isl-gesture-recognition/blob/main/backend/train_model.py) · [Prediction API](https://github.com/ISL-Connect/isl-gesture-recognition/blob/main/backend/isl_api.py) · [Practice screen](https://github.com/ISL-Connect/isl-gesture-recognition/blob/main/src/components/pages/PracticePage.tsx)

## [Developer Snippet Vault](https://github.com/Shreyank5478/developer-snippet-vault) · [Open the app](https://developer-snippet-vault.onrender.com/app)

`Python` `Flask` `PostgreSQL` `SQLite` `pytest` `Docker`

I built this on my own to save commands I wanted to reuse. The first version forgot everything when I restarted the server. Now I can save a command in the browser and pull it up in my terminal later.

I wrote 22 tests for the API and command-line tool. [This one](https://github.com/Shreyank5478/developer-snippet-vault/blob/main/tests/test_app.py#L137-L155) checks that a second user can’t see or delete the first user’s snippets.

## [Smart Campus](https://github.com/Shreyank5478/Smart-Campus-Service-Management) · [Open the app](https://campus-fdb87.web.app/)

`React` `TypeScript` `Firebase Authentication` `Cloud Firestore`

If I report a broken projector at college, how do I know someone’s working on it? I built Smart Campus independently so students can follow a repair from the first report to the fix.

One bug made every new request appear twice. React added the ticket, then Firestore sent it back. [I removed the extra update](https://github.com/Shreyank5478/Smart-Campus-Service-Management/commit/2b7086f9f39dc84d4e390ca8103b7c96a866732b) and let the Firestore listener handle the list.

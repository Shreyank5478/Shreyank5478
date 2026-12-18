# Hi, I’m Shreyank 👋

I’m in my final year of Computer Science and Design at SVIT, Vasad. I graduate in 2027 and I’m looking for an internship or a junior role in software development, machine learning, testing or automation.

[My portfolio](https://shreyank-parmar.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/shreyank7836/)

## Three projects I’d like to show you

### [ISL Connect](https://github.com/ISL-Connect/isl-gesture-recognition) · [Try it](https://sign-language-learner-de.web.app/)

ISL Connect was a team project, and I did most of the development. I worked on the whole process, from tracking hand landmarks with MediaPipe and training the model with scikit-learn to building the Flask API and the React and TypeScript app.

One challenge was getting the prediction to stay steady while someone held a sign. We smoothed the predictions across frames so the letter or number on screen wouldn’t keep changing. I also built Challenge Mode, streaks and achievements to give learners a reason to come back and practise.

[Model training](https://github.com/ISL-Connect/isl-gesture-recognition/blob/main/backend/train_model.py) · [Prediction API](https://github.com/ISL-Connect/isl-gesture-recognition/blob/main/backend/isl_api.py) · [Practice screen](https://github.com/ISL-Connect/isl-gesture-recognition/blob/main/src/components/pages/PracticePage.tsx)

### [Developer Snippet Vault](https://github.com/Shreyank5478/developer-snippet-vault) · [Open the web app](https://developer-snippet-vault.onrender.com/app)

I built Snippet Vault on my own. The first version forgot every command I saved as soon as I restarted the server. I added SQLite for local use and PostgreSQL for deployment. Now I can save a command in the browser and pull it up in the terminal through the same Flask API.

[One test I wrote](https://github.com/Shreyank5478/developer-snippet-vault/blob/main/tests/test_app.py#L137-L155) checks what happens when a second user tries to read or delete someone else’s snippets.

### [Smart Campus](https://github.com/Shreyank5478/Smart-Campus-Service-Management) · [Open the app](https://campus-fdb87.web.app/)

At college, I could report a broken projector, but how would I know if anyone had picked up the request? I built Smart Campus independently so students can follow a repair from the first report to the fix.

At first, each new request showed up twice. React added the new ticket to the list, then Firestore sent the same ticket back. [I removed the extra update](https://github.com/Shreyank5478/Smart-Campus-Service-Management/commit/2b7086f9f39dc84d4e390ca8103b7c96a866732b) and let the Firestore listener handle the list.

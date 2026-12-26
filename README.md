![Shreyank Parmar · Software development, testing and networks](assets/banner.svg)

I build web apps and test what happens when people use them. I’ve worked on API testing, real-time hand tracking and a campus repair tracker.

I’m studying Computer Science and Design at **SVIT Vasad** (2027). I’m looking for an **on-site internship of three months or more**, preferably in Vadodara. I’m especially interested in software development, testing and automation.

[Portfolio and project walkthroughs](https://shreyank-parmar.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/shreyank7836/)

## Selected projects

### [Developer Snippet Vault](https://github.com/Shreyank5478/developer-snippet-vault) · [Web app](https://developer-snippet-vault.onrender.com/app) · [Watch the demo](https://github.com/Shreyank5478/developer-snippet-vault/blob/main/docs/edit-snippet.gif)

I built a browser app and a command-line tool that share a Flask API. I can save a command in my browser, edit it from the terminal and keep the same snippet ID.

The project has **25 API and CLI tests** plus [six Playwright browser tests](https://github.com/Shreyank5478/developer-snippet-vault/tree/main/qa) covering edits, account switching, mobile rendering and more. One checks that a second account can’t overwrite a snippet, then reads it back as the owner to confirm the original code is intact.

[Update endpoint](https://github.com/Shreyank5478/developer-snippet-vault/blob/main/app.py#L284-L307) · [Account isolation test](https://github.com/Shreyank5478/developer-snippet-vault/blob/main/tests/test_app.py#L262-L275) · [CLI](https://github.com/Shreyank5478/developer-snippet-vault/blob/main/cli.py#L104-L117)

### [LinkWatch](https://github.com/Shreyank5478/LinkWatch) · [Watch the demo](https://github.com/Shreyank5478/LinkWatch/blob/main/docs/demo.gif)

A failed DNS lookup and a server returning HTTP 503 can both look like a website that won’t open. LinkWatch separates those cases and records DNS and HTTPS timings in a local HTML report and CSV. The [live dashboard](https://github.com/Shreyank5478/LinkWatch#live-dashboard) charts the last 120 samples and shows the median time for successful requests.

[Measurement code](https://github.com/Shreyank5478/LinkWatch/blob/main/linkwatch.py) · [Seven offline tests](https://github.com/Shreyank5478/LinkWatch/blob/main/test_linkwatch.py)

### [ISL Connect](https://github.com/ISL-Connect/isl-gesture-recognition) · [Try webcam practice](https://sign-language-learner-de.web.app/)

When I held a sign still, the predicted letter sometimes switched back and forth. Our team smoothed predictions across frames and held back results when two signs scored too closely.

I worked on hand tracking with MediaPipe, model training, the Flask API and the React practice screen. I built Challenge Mode so learners could pick a sign to practise.

[Training code](https://github.com/ISL-Connect/isl-gesture-recognition/blob/main/backend/train_model.py) · [Prediction API](https://github.com/ISL-Connect/isl-gesture-recognition/blob/main/backend/isl_api.py) · [Practice screen](https://github.com/ISL-Connect/isl-gesture-recognition/blob/main/src/components/pages/PracticePage.tsx)

### [Smart Campus](https://github.com/Shreyank5478/Smart-Campus-Service-Management) · [Web app](https://campus-fdb87.web.app/)

I built a repair tracker for students, technicians and administrators. The duplicate ticket came from two updates to the same React list. The form added a ticket locally, then the Firestore listener delivered it again.

I made the listener responsible for updating the list. The regression test replays the same update and checks that the student still sees exactly one ticket.

[Original fix](https://github.com/Shreyank5478/Smart-Campus-Service-Management/commit/2b7086f9f39dc84d4e390ca8103b7c96a866732b) · [Regression test](https://github.com/Shreyank5478/Smart-Campus-Service-Management/blob/main/src/App.test.tsx#L27-L45)

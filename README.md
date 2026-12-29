# JobGuard

JobGuard is a Flutter mobile app in development to help people assess foreign employment opportunities in Nepal. It brings together recruitment agency license lookup and a planned job-posting risk assessment tool to help users make more informed decisions.

## Features and status

| Feature | Status |
| --- | --- |
| Google sign-in | Implemented |
| Agency license lookup | Implemented using a limited registry dataset |
| Home dashboard | UI built with static sample statistics and recent checks |
| Job posting risk assessment | Backend and Flutter data-layer groundwork in place; user-facing scan screen is pending |
| Alerts and profile | Placeholder screens |

### Agency verification

Users can select an agency from the available registry and view its license number, recorded status, address and contact details where available. The included CSV contains **52 agency records** from the Department of Foreign Employment (DoFE) list.

A match indicates that the agency is present in the app's dataset. The dataset is a limited snapshot, so users should confirm current licensing information with DoFE. An agency missing from the dataset cannot be assumed to be unlicensed. A dedicated unverified test case is still planned.

### Job posting analysis

Users will be able to paste a foreign employment posting and receive a risk estimate with potential warning signs. The planned assessment uses logistic regression and TF-IDF to help identify suspicious postings.

This feature is still in development. Risk scores are intended as guidance and cannot establish whether a posting is genuine or fraudulent.

## Technology

- **Mobile:** Flutter and Dart
- **State management:** BLoC and Cubit
- **Backend:** Node.js and Express
- **Database:** MongoDB with Mongoose
- **Text classification:** `natural` with logistic regression

## Configuration

- Configure the Flutter app with the backend URL and Google sign-in settings for your environment.
- Configure the Node.js backend with a MongoDB connection and Google sign-in settings.
- Ensure the agency records are available in MongoDB for license lookup.
- Job scanning requires a trained model. The training dataset and saved model are still pending.

## Planned work

- Complete the paste-and-scan screen and display risk results.
- Add TF-IDF to the classification pipeline and evaluate the trained model.
- Expand and refresh the DoFE agency dataset and add unverified test cases.
- Connect dashboard statistics and recent checks to real activity.
- Develop the alerts and profile screens.

JobGuard is a work in progress. Always verify recruitment details through official sources before making employment or payment decisions.

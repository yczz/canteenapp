# Campus Lunch Review App

A mobile-style web app for reviewing school meals. Students can register, log in, view breakfast/lunch/dinner menus, post food reviews, use voice input, view rankings, and report inappropriate comments.

## Features

### Login and Registration

Users must log in before using the app.

Registration includes:

- Name
- Phone number
- Password
- Avatar upload, optional

If the user does not upload an avatar, the app automatically generates one.

The app also includes a **One-click Demo Login** button for quick testing.

### User Profiles and Avatars

Each review shows the reviewer's:

- Avatar
- Name
- Masked phone number

Example:

```text
138****0001
```

### Meal Menu

The app includes a menu page with:

- Breakfast
- Lunch
- Dinner

Each section shows the serving time and meal items.

### Post Reviews

Logged-in users can post a review with:

- Dish name
- Optional food photo
- Review text
- Taste score
- Temperature score
- Appearance score

Each score is from 0 to 10. The app automatically calculates the average score.

### Voice Input

The app supports voice input.

How to use it:

1. Click or tap an input box.
2. Tap the microphone button.
3. Speak your text.
4. The recognized text will be inserted into the selected input box.

Voice input requires browser microphone permission. Chrome or a modern mobile browser is recommended.

### Public Review Feed

All reviews appear in the public review feed.

Each review card includes:

- Food image
- User avatar
- User name
- Posting time
- Dish name
- Review text
- Average score
- Taste, temperature, and appearance scores

### Ranking System

The app automatically calculates rankings based on reviews for each dish.

Ranking rules:

- Higher average score ranks higher
- Lower average score ranks lower
- Best-rated food appears at the top
- Poorly rated food appears at the bottom

The ranking page shows:

- Overall average score
- Taste average
- Temperature average
- Appearance average
- Number of reviews

### Report System

Users can report inappropriate reviews.

Report reasons include:

- Inappropriate language
- Insulting or attacking others
- Privacy violation
- Fake review
- Other

After a review is reported, it shows a message saying it is waiting for admin review.

## Tech Stack

This app is built with:

- HTML
- CSS
- JavaScript
- localStorage
- Web Speech API

No backend server is required for the prototype.

## File Structure

```text
campus-lunch-review-app/
├── index.html      # Main web app file
├── README.md       # Project documentation
└── .nojekyll       # GitHub Pages helper file
```

## How to Run Locally

Download the project and open:

```text
index.html
```

You can open it directly in a browser.

## How to Deploy on GitHub Pages

1. Log in to GitHub.
2. Create a new repository, for example:

```text
campus-lunch-review-app
```

3. Upload these files:

```text
index.html
README.md
.nojekyll
```

4. Open the repository **Settings**.
5. Go to **Pages**.
6. Under **Build and deployment**, choose:

```text
Deploy from a branch
```

7. Select:

```text
Branch: main
Folder: /root
```

8. Click **Save**.
9. GitHub Pages will generate a website link.

The final link will look like this:

```text
https://your-username.github.io/campus-lunch-review-app/
```

## Important Data Notice

This app currently uses browser localStorage.

That means:

- Data stays saved in the same browser
- Refreshing the page will not delete the data
- Data does not sync between different phones or browsers
- One student's review will not automatically appear on another student's phone

To make this a real shared school-wide app, you would need a backend and database, such as:

- Firebase
- Supabase
- Node.js backend
- MySQL
- PostgreSQL

## Privacy and Safety Notice

This is a front-end prototype. It should not be used to collect real student private information without proper security protections.

For a real school deployment, you should add:

- Secure backend login
- Encrypted passwords
- Database storage
- Admin review dashboard
- Content moderation
- Strong privacy protection

## Project Status

This is a working prototype. It demonstrates the main user interface and interactions for a school meal review app.

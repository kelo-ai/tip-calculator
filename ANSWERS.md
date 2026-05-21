# ANSWERS.md

## 1. How to run
### Install dependencies
npm install

### Run development server
npm run dev

### Open in browser
http://localhost:5173

## 2. Stack & design choices
I choose React + Vite because React makes it easy to manage live state updates while typing, and Vite provides fast startup and simple configuration for frontend projects whereas it also helps for a robiist output of data upon calculations.

### Design Decision 1
I separated the app into two panels — inputs on the left and calculations on the right — so users can instantly see calculation changes without losing focus from the form.

### Design Decision 2
I used highlighted preset tip buttons with a distinct active state so users can quickly understand which percentage is currently selected.

## 3. Responsive & accessibility
On a 360px mobile screen, the layout switches to a single-column stacked layout with larger tap-friendly spacing.
On larger desktop screens like 1440px, the app uses a two-column layout to keep inputs and outputs visible simultaneously.

### Accessibility Consideration Implemented
I added keyboard-friendly tab navigation, visible focus states, and aria-labels for inputs.

### Accessibility Consideration Skipped
I did not implement screen reader live-region announcements for calculation updates due to time constraints.

## 4. AI usage
I used ChatGPT to:
- brainstorm component structure
- review validation edge cases
- improve responsive layout ideas
- i didnot knew enough css which is being felt tough so i used
  to identify easyone for me to understand
One AI-generated idea used fixed-width containers, but I changed it to a responsive CSS grid layout because fixed widths caused overflow issues on small mobile screens.


## 5. Honest gap
One area that still needs improvement is animation and interaction polish.
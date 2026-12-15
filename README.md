# The Classroom of Memories

An interactive 3D Teachers' Day experience that turns a personalised message into a visual journey through a classroom, memories and a universe of gratitude.

The experience uses a faculty selection value in the URL to personalise the teacher shown in the story.

## Experience

The project combines:
- A multi-scene interactive narrative
- A 3D classroom and galaxy-inspired visual environment
- Faculty-specific names and messages
- Animated transitions and on-screen storytelling
- Sound cues and ambient audio controls
- Navigation through the experience and replay support

## Technology

- React 19
- TypeScript
- TanStack Start and TanStack Router
- Three.js
- React Three Fiber and Drei
- Motion
- Tailwind CSS
- Radix UI components

## Run locally

Prerequisites: Node.js and npm.

~~~bash
git clone https://github.com/eswarc440-lgtm/stellar-memories.git
cd stellar-memories
npm install
npm run dev
~~~

## Personalisation

The home route accepts the faculty selection using the query parameter named to. Example:

~~~text
/?to=anitha
~~~

Use a faculty key supported by the project's faculty data source.

## Available scripts

| Command | Purpose |
|---|---|
| npm run dev | Start the development server |
| npm run build | Create a production build |
| npm run build:dev | Create a development-mode build |
| npm run preview | Preview the production build |
| npm run lint | Run ESLint |
| npm run format | Format files with Prettier |

## Accessibility and privacy

Provide keyboard-accessible navigation, allow users to control audio, and ensure that personalised messages contain only information appropriate for the intended recipient.

## Project status

An evolving interactive frontend experience. Test all faculty links and media assets before publishing.

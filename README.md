## FwdTech

Tech news site for startups, companies and industry trends, built in React.

- Live app: https://sairohitp.github.io/fwdtech/
- Project page: https://sairohitp.github.io/fwdtech/project/
- All projects: https://sairohitp.github.io/portfolio/

### Features

- Curated tech news articles
- Category browsing
- Responsive reading layout

### Tech stack

React (Create React App).

### About this project

#### Overview
FwdTech is a modern tech news platform inspired by TechCrunch, delivering cutting-edge articles on startups, companies, and industry trends. Designed for seamless browsing and reading, FwdTech aims to be a go-to source for tech enthusiasts and professionals.

#### Features
- Curated tech news and insights
- Clean, responsive UI
- Optimized for readability and user engagement
- Potential interaction and donation options (future scope)

#### Tech Stack
- **Frontend**: React, Vite, ShadCN, Tailwind CSS
- **Backend**: TBD (optional; may use Node.js/Express)
- **Database**: TBD (optional; may use MongoDB Atlas)
- **Deployment**: Vercel (frontend), TBD (backend, if needed)

#### Installation
##### Prerequisites
- Node.js (latest LTS recommended)
- Git

##### Steps
```sh
git clone https://github.com/sssairohit/fwdtech.git
cd fwdtech
```

#### Structure
```
FwdTech/
├── client/    # Frontend (React)
├── server/    # Backend (if needed)
├── README.md  # Project documentation
```

#### Contributing
1. Fork the repository
2. Create a feature branch (`feature/your-feature`)
3. Commit changes with meaningful messages
4. Push to your fork and open a pull request

#### License
MIT License

### Run locally

| Task | Command |
|---|---|
| Install | `cd client` then `npm install` |
| Run the dev server | `npm start` |
| Build | `npm run build` |
| Build the project page | `make site` |
| Preview the project page | `make serve`, then visit http://localhost:8000 |
| Run the tests | `make test` |
| Run in Docker | `make docker`, then visit http://localhost:8080 |

### Project structure

| Path | Contents |
|---|---|
| `LICENSE` | License |
| `README.md` | This file |
| `client` | Folder |
| `package-lock.json` | File |
| `package.json` | npm scripts and dependencies |
| `server` | Folder |

### License

See [LICENSE](LICENSE).

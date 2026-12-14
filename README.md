# 🎬 Movie Search App

A simple and responsive movie search website. Type a movie name, click **search**, and instantly see its poster, rating, release details, cast and crew. Built with **HTML, CSS and JavaScript** using the free **OMDb API**.

🔗 **Live Demo:** _add your Netlify link here_
📦 **Repository:** https://github.com/bhukyatejanayak07-bot/movie-searching-app

---

## ✨ Features

- 🔍 Search any movie by its title (for example, `Baahubali`)
- 🖼️ Shows the movie poster
- ⭐ Shows the IMDb rating
- 📅 Shows year, release date and runtime
- 🎥 Shows director, writer and actors
- 🌐 Shows language and country
- ⚠️ Shows a clear message when the movie is not found or the request fails
- 📱 Mobile-friendly layout using the viewport meta tag

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure |
| CSS3 | Styling (centered layout, aquamarine background) |
| JavaScript (ES6) | Search logic, `async/await`, `fetch` API, DOM updates |
| [OMDb API](https://www.omdbapi.com/) | Movie data source |
| Netlify | Hosting and deployment |

---

## 📁 Project Structure

```
movie-searching-app/
├── MovieApp.html   # Page layout and JavaScript logic
├── movie.css       # Styles
└── README.md       # Project documentation
```

---

## ⚙️ How It Works

1. The user types a movie name in the input box.
2. Clicking **search** calls the `getmovie()` function.
3. The function sends a request to the OMDb API using the movie title and an API key:
   ```
   http://www.omdbapi.com/?t=<movie-name>&apikey=<your-api-key>
   ```
4. The response is converted to JSON.
5. If the movie is found, its details are shown in a card on the page. If not, the error message from the API is shown.
6. A `try...catch` block handles network errors and shows the error message to the user.

---

## 🚀 Getting Started

### Run locally

1. Clone the repository:
   ```bash
   git clone https://github.com/bhukyatejanayak07-bot/movie-searching-app.git
   ```
2. Open the project folder:
   ```bash
   cd movie-searching-app
   ```
3. Open `MovieApp.html` in your browser (or use the VS Code **Live Server** extension).

### Get your own API key

1. Go to [omdbapi.com/apikey.aspx](https://www.omdbapi.com/apikey.aspx).
2. Choose the free plan and register with your email.
3. Activate the key from the email you receive.
4. Replace the value of `Apikey` in `MovieApp.html` with your key.

---

## 🌍 Deployment on Netlify

1. Push the project to GitHub.
2. Sign in to [Netlify](https://www.netlify.com/) and click **Add new site → Import an existing project**.
3. Connect your GitHub account and choose this repository.
4. Leave the build command empty and set the publish directory to the project root.
5. Click **Deploy**. Netlify gives you a live link.

> 💡 Netlify opens `index.html` by default, so rename `MovieApp.html` to `index.html` before deploying.

---

## 📸 Usage

1. Open the website.
2. Type a movie name such as `Baahubali`, `Inception` or `RRR`.
3. Click **search**.
4. View the movie card with all the details.

---

## 🔮 Future Improvements

- Show a list of results with a search-as-you-type feature
- Add a plot summary and a movie trailer
- Improve the design with cards, animations and a dark mode
- Save favourite movies and show search history
- Serve API requests over HTTPS and keep the API key out of the front-end code

---

## 👨‍💻 Author

**Bhukya Teja Nayak**
B.Tech student, NIT Agartala

- GitHub: [@bhukyatejanayak07-bot](https://github.com/bhukyatejanayak07-bot)

---

## 🙏 Acknowledgements

- [OMDb API](https://www.omdbapi.com/) for the free movie data
- [Netlify](https://www.netlify.com/) for free hosting

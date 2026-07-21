# Chidera-Game
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Chidera APK & Games Hub</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>🎮 Chidera APK & Games Hub 📱</h1>
    <nav>
      <ul>
        <li><a href="#apps">Applications</a></li>
        <li><a href="#games">Games</a></li>
        <li><a href="#myapps">My Apps</a></li>
      </ul>
    </nav>
  </header>

  <section id="apps">
    <h2>Discover Applications</h2>
    <p>Explore apps from official sources:</p>
    <ul>
      <li><a href="https://play.google.com/store">Google Play Store</a></li>
      <li><a href="https://apps.apple.com/">Apple App Store</a></li>
      <li><a href="https://www.microsoft.com/store">Microsoft Store</a></li>
    </ul>
  </section>

  <section id="games">
    <h2>Games Showcase</h2>
    <p>Watch trailers and gameplay:</p>
    <!-- YouTube Embed -->
    <iframe width="560" height="315" src="https://www.youtube.com/embed/3JZ_D3ELwOQ" frameborder="0" allowfullscreen></iframe>
  </section>

  <section id="myapps">
    <h2>My Own Apps & Games</h2>
    <p>Download APKs I’ve created:</p>
    <a href="apps/myapp.apk" download>⬇️ Download My App</a>
    <a href="games/mygame.apk" download>⬇️ Download My Game</a>
  </section>

  <footer>
    <p>&copy; 2026 Chidera APK & Games Hub</p>
  </footer>
</body>
</html>
body {
  font-family: 'Segoe UI', Arial, sans-serif;
  margin: 0;
  background: #0d0d0d;
  color: #eee;
}

header {
  background: linear-gradient(90deg, #00c6ff, #0072ff);
  color: #fff;
  padding: 1.5rem;
  text-align: center;
}

nav ul {
  list-style: none;
  display: flex;
  justify-content: center;
  gap: 2rem;
  margin: 1rem 0 0;
  padding: 0;
}

nav ul li a {
  color: #fff;
  text-decoration: none;
  font-weight: bold;
}

nav ul li a:hover {
  color: #ffcc00;
}

section {
  padding: 2rem;
  margin: 1rem;
  background: #1a1a1a;
  border-radius: 10px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.5);
}

section h2 {
  color: #00c6ff;
}

a[download] {
  display: inline-block;
  margin-top: 1rem;
  padding: 10px 15px;
  background: #0072ff;
  color: #fff;
  text-decoration: none;
  border-radius: 5px;
}

a[download]:hover {
  background: #ffcc00;
  color: #000;
}

footer {
  background: #000;
  color: #aaa;
  text-align: center;
  padding: 1rem;
  margin-top: 2rem;
}
// Smooth scroll for navigation links
document.querySelectorAll("nav ul li a").forEach(link => {
  link.addEventListener("click", function(event) {
    event.preventDefault();
    const targetId = this.getAttribute("href").substring(1);
    const targetSection = document.getElementById(targetId);
    targetSection.scrollIntoView({ behavior: "smooth" });
  });
});

// Highlight active section in nav while scrolling
window.addEventListener("scroll", () => {
  const sections = document.querySelectorAll("section");
  const scrollPos = window.scrollY + 100;

  sections.forEach(section => {
    if (scrollPos >= section.offsetTop && scrollPos < section.offsetTop + section.offsetHeight) {
      document.querySelectorAll("nav ul li a").forEach(link => {
        link.classList.remove("active");
        if (link.getAttribute("href").substring(1) === section.id) {
          link.classList.add("active");
        }
      });
    }
  });
});

// Fade-in animation when sections come into view
const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add("fade-in");
    }
  });
});

document.querySelectorAll("section").forEach(section => {
  observer.observe(section);
});

// Simple gallery effect for apps/games (optional)
const galleryItems = document.querySelectorAll(".gallery-item");
galleryItems.forEach(item => {
  item.addEventListener("click", () => {
    alert(`You selected: ${item.dataset.name}`);
  });
});

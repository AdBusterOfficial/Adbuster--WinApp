<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>AdBuster Research Notes — Podcast</title>

<script src="https://cdn.jsdelivr.net/npm/marked/marked.min.js"></script>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 0;
    background: #ffffff;
    color: #1f2328;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI",
                 Helvetica, Arial, sans-serif;
    line-height: 1.6;
}

.container {
    max-width: 1050px;
    margin: 35px auto;
    padding: 0 32px;
}

.header {
    border-bottom: 1px solid #d1d9e0;
    padding-bottom: 18px;
    margin-bottom: 30px;
}

.header h1 {
    font-size: 25px;
    font-weight: 600;
    margin: 0;
}

.header p {
    color: #59636e;
    margin: 5px 0 0;
    font-size: 14px;
}

#content {
    min-height: 300px;
}

#content img {
    display: block;
    max-width: 100%;
    height: auto;
    margin: 20px auto;
}

#content img[alt="AdBuster Research Notes Podcast"] {
    width: 100%;
    max-width: 700px;
}

#content img[alt="Footer"] {
    width: 100%;
    max-width: 700px;
    height: auto;
}

#content h1 {
    font-size: 30px;
    border-bottom: 1px solid #d1d9e0;
    padding-bottom: 10px;
}

#content h2 {
    font-size: 23px;
    border-bottom: 1px solid #d8dee4;
    padding-bottom: 7px;
    margin-top: 32px;
}

#content h3 {
    font-size: 18px;
    margin-top: 25px;
}

#content a {
    color: #0969da;
    text-decoration: none;
}

#content a:hover {
    text-decoration: underline;
}

#content code {
    background: #f6f8fa;
    padding: 3px 6px;
    border-radius: 4px;
    font-size: 90%;
    overflow-wrap: anywhere;
}

#content hr {
    border: 0;
    border-top: 1px solid #d1d9e0;
    margin: 30px 0;
}

#content ul {
    padding-left: 28px;
}

#content li {
    margin: 5px 0;
}

.status {
    color: #656d76;
    padding: 20px 0;
}

@media (max-width: 650px) {
    .container {
        margin: 20px auto;
        padding: 0 18px;
    }

    #content h1 {
        font-size: 25px;
    }

    #content h2 {
        font-size: 21px;
    }
}
</style>
</head>

<body>

<div class="container">

    <header class="header">
        <h1>AdBuster Research Notes — Podcast</h1>
        <p>Audio editions and technical discussions</p>
    </header>

    <main id="content">
        <p class="status">Loading podcast information...</p>
    </main>

</div>

<script>
async function loadPodcast() {
    const content = document.getElementById("content");

    try {
        const response = await fetch("README.md");

        if (!response.ok) {
            throw new Error("README.md could not be loaded.");
        }

        const markdown = await response.text();

        if (typeof marked === "undefined") {
            throw new Error("Markdown renderer could not be loaded.");
        }

        content.innerHTML = marked.parse(markdown);

        // Resolve images relative to the README file.
        content.querySelectorAll("img[src]").forEach(img => {
            img.src = new URL(
                img.getAttribute("src"),
                window.location.href
            ).href;
        });

        // Open external links in a new tab.
        content.querySelectorAll("a[href]").forEach(link => {
            const href = link.getAttribute("href");

            if (href && !href.startsWith("#")) {
                link.target = "_blank";
                link.rel = "noopener noreferrer";
            }
        });

    } catch (error) {
        content.innerHTML =
            '<p class="status">Unable to load podcast information.</p>';

        console.error(error);
    }
}

loadPodcast();
</script>

</body>
</html>


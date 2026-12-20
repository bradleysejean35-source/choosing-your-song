# choosing-your-song

<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Choosing Your Song</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    background: #100c18;
    color: white;
    font-family: Arial, sans-serif;
}

header {
    padding: 22px 7%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 15px;
    border-bottom: 1px solid #342342;
    flex-wrap: wrap;
}

.logo {
    font-size: 23px;
    font-weight: bold;
    color: #c49aff;
}

select, input, button {
    padding: 12px;
    border-radius: 9px;
    border: 1px solid #49345f;
    background: #21172e;
    color: white;
}

main {
    max-width: 1000px;
    margin: auto;
    padding: 35px 20px;
}

.hero {
    text-align: center;
    padding: 45px 10px;
    background: linear-gradient(135deg, #351653, #171020);
    border-radius: 20px;
}

h1 {
    font-size: clamp(30px, 6vw, 48px);
    color: #d5b5ff;
}

h2 {
    color: #d5b5ff;
}

p {
    color: #c6b7d5;
    line-height: 1.6;
}

.controls {
    display: flex;
    gap: 10px;
    flex-wrap: wrap;
    margin: 20px 0;
}

input {
    flex: 1;
    min-width: 180px;
}

button {
    cursor: pointer;
    background: #853bd1;
    border: 0;
    font-weight: bold;
}

button:hover {
    background: #a65bea;
}

.player {
    background: #21172e;
    padding: 22px;
    border-radius: 16px;
    margin-top: 25px;
}

iframe {
    width: 100%;
    height: 220px;
    border: 0;
    border-radius: 12px;
    margin-top: 15px;
}

#message {
    color: #d5b5ff;
    font-size: 14px;
}

.favorite-row {
    display: flex;
    align-items: center;
    gap: 10px;
    margin: 12px 0;
    padding: 12px;
    background: #30213e;
    border-radius: 10px;
}

.favorite-label {
    flex: 1;
    overflow-wrap: anywhere;
    font-size: 13px;
}

footer {
    text-align: center;
    padding: 35px;
    color: #9583a8;
}

@media (max-width: 600px) {
    header {
        justify-content: center;
    }

    .logo {
        font-size: 19px;
    }

    .controls button {
        width: 100%;
    }

    .favorite-row {
        flex-wrap: wrap;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">♫ CHOOSING YOUR SONG</div>

    <select id="language" aria-label="Language">
        <option value="fr">🇫🇷 Français</option>
        <option value="en">🇬🇧 English</option>
        <option value="es">🇪🇸 Español</option>
        <option value="de">🇩🇪 Deutsch</option>
        <option value="it">🇮🇹 Italiano</option>
        <option value="pt">🇵🇹 Português</option>
        <option value="ja">🇯🇵 日本語</option>
        <option value="zh">🇨🇳 中文</option>
        <option value="ko">🇰🇷 한국어</option>
        <option value="ar">🇸🇦 العربية</option>
        <option value="ru">🇷🇺 Русский</option>
        <option value="hi">🇮🇳 हिन्दी</option>
    </select>
</header>

<main>

    <section class="hero">
        <h1 id="welcome">Trouve ton univers.</h1>
        <h2 id="subtitle">Choisis ta chanson.</h2>
        <p id="tagline">
            Un monde. Une passion. Des millions de chansons.
        </p>
    </section>

    <section class="player">
        <h2 id="listen">🎧 Écouter de la musique</h2>

        <p id="instruction">
            Colle un lien YouTube ou Spotify pour lancer ton morceau.
        </p>

        <div class="controls">
            <input
                id="musicUrl"
                type="url"
                placeholder="Colle ton lien musical ici..."
            >

            <button id="playButton">▶ Écouter</button>
            <button id="saveButton">❤️ Ajouter aux favoris</button>
        </div>

        <div id="message" aria-live="polite"></div>
        <div id="musicPlayer"></div>
    </section>

    <section class="player">
        <h2 id="favoritesTitle">❤️ Mes favoris</h2>

        <p id="favoriteHelp">
            Enregistre les liens de tes chansons préférées.
        </p>

        <div id="favorites"></div>
    </section>

</main>

<footer>
    CHOOSING YOUR SONG © 2026 · Made for music lovers 💜
</footer>

<script>

const translations = {
fr: {
welcome:"Trouve ton univers.",
subtitle:"Choisis ta chanson.",
tagline:"Un monde. Une passion. Des millions de chansons.",
listen:"🎧 Écouter de la musique",
instruction:"Colle un lien YouTube ou Spotify pour lancer ton morceau.",
play:"▶ Écouter",
save:"❤️ Ajouter aux favoris",
favorites:"❤️ Mes favoris",
help:"Enregistre les liens de tes chansons préférées.",
invalid:"Lien YouTube ou Spotify non reconnu.",
saved:"Ajouté aux favoris.",
remove:"Retirer",
empty:"Aucun favori pour le moment.",
duplicate:"Cette chanson est déjà dans tes favoris."
},

en: {
welcome:"Find your sound.",
subtitle:"Choose your song.",
tagline:"One world. One passion. Millions of songs.",
listen:"🎧 Listen to music",
instruction:"Paste a YouTube or Spotify link to play your song.",
play:"▶ Listen",
save:"❤️ Add to favorites",
favorites:"❤️ My favorites",
help:"Save links to your favorite songs.",
invalid:"YouTube or Spotify link not recognized.",
saved:"Added to favorites.",
remove:"Remove",
empty:"No favorites yet.",
duplicate:"This song is already in your favorites."
},

es: {
welcome:"Encuentra tu sonido.",
subtitle:"Elige tu canción.",
tagline:"Un mundo. Una pasión. Millones de canciones.",
listen:"🎧 Escuchar música",
instruction:"Pega un enlace de YouTube o Spotify.",
play:"▶ Escuchar",
save:"❤️ Añadir a favoritos",
favorites:"❤️ Favoritos",
help:"Guarda tus canciones favoritas.",
invalid:"Enlace no reconocido.",
saved:"Añadido a favoritos.",
remove:"Eliminar",
empty:"Aún no hay favoritos.",
duplicate:"Esta canción ya está en favoritos."
},

de: {
welcome:"Finde deinen Sound.",
subtitle:"Wähle deinen Song.",
tagline:"Eine Welt. Eine Leidenschaft. Millionen Songs.",
listen:"🎧 Musik hören",
instruction:"Füge einen YouTube- oder Spotify-Link ein.",
play:"▶ Anhören",
save:"❤️ Zu Favoriten hinzufügen",
favorites:"❤️ Favoriten",
help:"Speichere deine Lieblingssongs.",
invalid:"Link nicht erkannt.",
saved:"Zu Favoriten hinzugefügt.",
remove:"Entfernen",
empty:"Noch keine Favoriten.",
duplicate:"Dieser Song ist bereits gespeichert."
},

it: {
welcome:"Trova il tuo sound.",
subtitle:"Scegli la tua canzone.",
tagline:"Un mondo. Una passione. Milioni di canzoni.",
listen:"🎧 Ascolta musica",
instruction:"Incolla un link YouTube o Spotify.",
play:"▶ Ascolta",
save:"❤️ Aggiungi ai preferiti",
favorites:"❤️ Preferiti",
help:"Salva le tue canzoni preferite.",
invalid:"Link non riconosciuto.",
saved:"Aggiunto ai preferiti.",
remove:"Rimuovi",
empty:"Nessun preferito.",
duplicate:"Questa canzone è già nei preferiti."
},

pt: {
welcome:"Encontre seu som.",
subtitle:"Escolha sua música.",
tagline:"Um mundo. Uma paixão. Milhões de músicas.",
listen:"🎧 Ouvir música",
instruction:"Cole um link do YouTube ou Spotify.",
play:"▶ Ouvir",
save:"❤️ Adicionar aos favoritos",
favorites:"❤️ Favoritos",
help:"Salve suas músicas favoritas.",
invalid:"Link não reconhecido.",
saved:"Adicionado aos favoritos.",
remove:"Remover",
empty:"Nenhum favorito ainda.",
duplicate:"Esta música já está nos favoritos."
},

ja: {
welcome:"あなたの音を見つけよう。",
subtitle:"曲を選ぼう。",
tagline:"ひとつの世界。ひとつの情熱。無数の音楽。",
listen:"🎧 音楽を聴く",
instruction:"YouTubeまたはSpotifyのリンクを貼り付けてください。",
play:"▶ 再生",
save:"❤️ お気に入りに追加",
favorites:"❤️ お気に入り",
help:"お気に入りの曲を保存しましょう。",
invalid:"リンクを認識できません。",
saved:"お気に入りに追加しました。",
remove:"削除",
empty:"お気に入りはまだありません。",
duplicate:"すでにお気に入りに登録されています。"
},

zh: {
welcome:"找到你的声音。",
subtitle:"选择你的歌曲。",
tagline:"一个世界。一份热爱。无数音乐。",
listen:"🎧 听音乐",
instruction:"粘贴 YouTube 或 Spotify 链接。",
play:"▶ 播放",
save:"❤️ 添加到收藏",
favorites:"❤️ 我的收藏",
help:"保存你喜欢的歌曲。",
invalid:"无法识别链接。",
saved:"已添加到收藏。",
remove:"删除",
empty:"暂时没有收藏。",
duplicate:"这首歌已经收藏了。"
},

ko: {
welcome:"나만의 사운드를 찾아보세요.",
subtitle:"노래를 선택하세요.",
tagline:"하나의 세계. 하나의 열정. 수백만 곡.",
listen:"🎧 음악 듣기",
instruction:"YouTube 또는 Spotify 링크를 붙여넣으세요.",
play:"▶ 듣기",
save:"❤️ 즐겨찾기 추가",
favorites:"❤️ 즐겨찾기",
help:"좋아하는 노래를 저장하세요.",
invalid:"링크를 인식할 수 없습니다.",
saved:"즐겨찾기에 추가되었습니다.",
remove:"삭제",
empty:"아직 즐겨찾기가 없습니다.",
duplicate:"이미 즐겨찾기에 있습니다."
},

ar: {
welcome:"اكتشف عالمك الموسيقي.",
subtitle:"اختر أغنيتك.",
tagline:"عالم واحد. شغف واحد. ملايين الأغاني.",
listen:"🎧 استمع إلى الموسيقى",
instruction:"الصق رابط YouTube أو Spotify.",
play:"▶ استمع",
save:"❤️ أضف إلى المفضلة",
favorites:"❤️ المفضلة",
help:"احفظ أغانيك المفضلة.",
invalid:"الرابط غير معروف.",
saved:"تمت الإضافة إلى المفضلة.",
remove:"حذف",
empty:"لا توجد مفضلات بعد.",
duplicate:"الأغنية موجودة بالفعل."
},

ru: {
welcome:"Найди свой звук.",
subtitle:"Выбери свою песню.",
tagline:"Один мир. Одна страсть. Миллионы песен.",
listen:"🎧 Слушать музыку",
instruction:"Вставь ссылку YouTube или Spotify.",
play:"▶ Слушать",
save:"❤️ В избранное",
favorites:"❤️ Избранное",
help:"Сохраняй любимые песни.",
invalid:"Ссылка не распознана.",
saved:"Добавлено в избранное.",
remove:"Удалить",
empty:"Пока нет избранного.",
duplicate:"Эта песня уже сохранена."
},

hi: {
welcome:"अपनी धुन खोजें।",
subtitle:"अपना गाना चुनें।",
tagline:"एक दुनिया। एक जुनून। लाखों गाने।",
listen:"🎧 संगीत सुनें",
instruction:"YouTube या Spotify लिंक पेस्ट करें।",
play:"▶ सुनें",
save:"❤️ पसंदीदा में जोड़ें",
favorites:"❤️ पसंदीदा",
help:"अपने पसंदीदा गाने सहेजें।",
invalid:"लिंक पहचाना नहीं गया।",
saved:"पसंदीदा में जोड़ा गया।",
remove:"हटाएं",
empty:"अभी कोई पसंदीदा नहीं है।",
duplicate:"यह गाना पहले से पसंदीदा में है।"
}
};

let current = "fr";

function t(key) {
    return translations[current][key] || translations.fr[key] || "";
}

function applyLanguage() {
    current = document.getElementById("language").value;

    document.documentElement.lang = current;
    document.documentElement.dir = current === "ar" ? "rtl" : "ltr";

    const ids = {
        welcome:"welcome",
        subtitle:"subtitle",
        tagline:"tagline",
        listen:"listen",
        instruction:"instruction",
        favorites:"favoritesTitle",
        help:"favoriteHelp"
    };

    Object.keys(ids).forEach(key => {
        document.getElementById(ids[key]).textContent = t(key);
    });

    document.getElementById("playButton").textContent = t("play");
    document.getElementById("saveButton").textContent = t("save");

    renderFavorites();
}

function embedUrl(raw) {
    try {
        const u = new URL(raw);
        let id;

        if (
            ["youtube.com", "www.youtube.com",
             "m.youtube.com", "youtu.be"].includes(u.hostname)
        ) {
            if (u.hostname === "youtu.be") {
                id = u.pathname.slice(1).split("/")[0];
            } else if (u.pathname.startsWith("/embed/")) {
                id = u.pathname.split("/")[2];
            } else if (u.pathname === "/watch") {
                id = u.searchParams.get("v");
            } else if (u.pathname.startsWith("/shorts/")) {
                id = u.pathname.split("/")[2];
            }

            if (!id || !/^[a-zA-Z0-9_-]{11}$/.test(id)) return null;

            return "https://www.youtube-nocookie.com/embed/" +
                encodeURIComponent(id);
        }

        if (u.hostname === "open.spotify.com") {
            const parts = u.pathname.split("/").filter(Boolean);

            if (
                parts.length < 2 ||
                !["track", "album", "playlist",
                  "episode", "show"].includes(parts[0])
            ) return null;

            return "https://open.spotify.com/embed/" +
                parts[0] + "/" + encodeURIComponent(parts[1]);
        }

    } catch (e) {}

    return null;
}

function playMusic(raw = null) {
    const input = document.getElementById("musicUrl");
    const url = embedUrl(raw || input.value.trim());
    const area = document.getElementById("musicPlayer");
    const message = document.getElementById("message");

    if (!url) {
        message.textContent = t("invalid");
        return;
    }

    area.innerHTML = "";

    const frame = document.createElement("iframe");

    frame.src = url;
    frame.title = "Lecteur musical";
    frame.allow = "autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture";
    frame.allowFullscreen = true;

    area.appendChild(frame);
    message.textContent = "";
}

function getFavorites() {
    try {
        const data = JSON.parse(localStorage.getItem("cys-favorites") || "[]");
        return Array.isArray(data) ? data.filter(x => typeof x === "string") : [];
    } catch (e) {
        return [];
    }
}

function saveFavorite() {
    const raw = document.getElementById("musicUrl").value.trim();
    const message = document.getElementById("message");

    if (!embedUrl(raw)) {
        message.textContent = t("invalid");
        return;
    }

    const items = getFavorites();

    if (items.includes(raw)) {
        message.textContent = t("duplicate");
        return;
    }

    items.push(raw);

    localStorage.setItem("cys-favorites", JSON.stringify(items));

    message.textContent = t("saved");

    renderFavorites();
}

function removeFavorite(url) {
    const items = getFavorites().filter(x => x !== url);

    localStorage.setItem("cys-favorites", JSON.stringify(items));

    renderFavorites();
}

function renderFavorites() {
    const area = document.getElementById("favorites");
    area.innerHTML = "";

    const items = getFavorites();

    if (!items.length) {
        area.textContent = t("empty");
        return;
    }

    items.forEach(url => {
        const row = document.createElement("div");
        row.className = "favorite-row";

        const play = document.createElement("button");
        play.textContent = "▶";
        play.setAttribute("aria-label", t("play"));
        play.onclick = () => {
            document.getElementById("musicUrl").value = url;
            playMusic(url);
        };

        const label = document.createElement("span");
        label.className = "favorite-label";
        label.textContent = url;

        const remove = document.createElement("button");
        remove.textContent = t("remove");
        remove.onclick = () => removeFavorite(url);

        row.append(play, label, remove);
        area.appendChild(row);
    });
}

document.getElementById("language")
    .addEventListener("change", applyLanguage);

document.getElementById("playButton")
    .addEventListener("click", () => playMusic());

document.getElementById("saveButton")
    .addEventListener("click", saveFavorite);

applyLanguage();

</script>

</body>
</html>

<section class="player" id="discovery">
    <h2>🔎 Découvrir de la musique</h2>

    <p>Recherche un titre, un artiste ou un album.</p>

    <form class="controls" id="searchForm">
        <input
            id="searchInput"
            type="search"
            placeholder="Ex : Gazo, Tiakola, Messi..."
            required
        >
        <button type="submit">Rechercher</button>
    </form>

    <div id="searchMessage" aria-live="polite"></div>
    <div id="searchResults" class="music-grid"></div>
</section>

.music-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
    gap: 16px;
    margin-top: 20px;
}

.music-card {
    background: #30213e;
    padding: 14px;
    border-radius: 14px;
    min-width: 0;
}

.music-card img {
    width: 100%;
    aspect-ratio: 1;
    object-fit: cover;
    border-radius: 10px;
}

.music-card h3 {
    font-size: 16px;
    margin-bottom: 5px;
}

.music-card p {
    font-size: 13px;
    margin-top: 5px;
}

.music-card audio {
    width: 100%;
    margin-top: 10px;
}

.music-card a {
    display: inline-block;
    color: #d5b5ff;
    margin-top: 10px;
    font-size: 13px;
}

#searchMessage {
    color: #d5b5ff;
    margin-top: 12px;
}

const searchForm = document.getElementById("searchForm");

searchForm.addEventListener("submit", async (event) => {
    event.preventDefault();

    const query = document.getElementById("searchInput").value.trim();
    const results = document.getElementById("searchResults");
    const message = document.getElementById("searchMessage");

    if (!query) return;

    results.innerHTML = "";
    message.textContent = "Recherche en cours...";

    try {
        const response = await fetch(
            "https://itunes.apple.com/search?term=" +
            encodeURIComponent(query) +
            "&entity=song&limit=24"
        );

        if (!response.ok) {
            throw new Error("Erreur de recherche");
        }

        const data = await response.json();

        if (!data.results.length) {
            message.textContent = "Aucun morceau trouvé.";
            return;
        }

        message.textContent =
            data.results.length + " morceaux trouvés.";

        data.results.forEach(song => {
            const card = document.createElement("article");
            card.className = "music-card";

            const cover = document.createElement("img");
            cover.src = song.artworkUrl100.replace(
                "100x100bb",
                "300x300bb"
            );
            cover.alt = "Pochette de " + song.trackName;
            cover.loading = "lazy";

            const title = document.createElement("h3");
            title.textContent = song.trackName;

            const artist = document.createElement("p");
            artist.textContent = song.artistName;

            card.append(cover, title, artist);

            if (song.previewUrl) {
                const audio = document.createElement("audio");
                audio.controls = true;
                audio.preload = "none";
                audio.src = song.previewUrl;

                audio.addEventListener("play", () => {
                    document.querySelectorAll(
                        "#searchResults audio"
                    ).forEach(other => {
                        if (other !== audio) other.pause();
                    });
                });

                card.appendChild(audio);
            } else {
                const unavailable = document.createElement("p");
                unavailable.textContent =
                    "Extrait non disponible.";
                card.appendChild(unavailable);
            }

            const link = document.createElement("a");
            link.href = song.trackViewUrl;
            link.target = "_blank";
            link.rel = "noopener noreferrer";
            link.textContent = "Voir le morceau ↗";

            card.appendChild(link);
            results.appendChild(card);
        });

    } catch (error) {
        message.textContent =
            "Impossible de charger les résultats. Réessaie.";
    }
});

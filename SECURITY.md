# Security

**[github.com/etherka01/platine](https://github.com/etherka01/platine) is the only official place to download Platine.** It isn't on any other website or app store. If you find it elsewhere, or if someone sends you the file, don't open it: get it from [the releases page](https://github.com/etherka01/platine/releases/latest) instead.

## How Platine protects you

- **Signed updates.** From version 1.20, every update is signed on the author's own computer, with a key that GitHub doesn't have. The **Update** button refuses anything else, so a stolen GitHub account isn't enough to send you a fake Platine.
- **Checked before release.** The Windows installer is taken apart and compared, file by file, with what the source code produces. One unexplained byte, and it isn't released.
- **Verified components.** Platine uses yt-dlp to find sound online, and keeps it up to date. Each version must carry the signature of yt-dlp's authors.
- **Your files stay yours.** No account, no ads, no tracking, and your music never leaves your computer. Platine goes online to look up songs and artwork (Deezer, Apple, Spotify's image server), to fetch sound (YouTube, SoundCloud, or a link you paste) and to look for updates (GitHub). All it sends is what it's looking for: a title, an artist.
- **No administrator rights**, on Windows or on a Mac. The microphone only opens on the screen that digitizes records and tapes.

Platine isn't signed with a paid Microsoft or Apple certificate yet, which is why your computer shows a warning the first time.

## Check your download

Every release lists the SHA-256 fingerprint of its two installers. If yours is identical, your file is the right one, untouched.

On Windows, open PowerShell and paste:

```powershell
Get-FileHash "$HOME\Downloads\Platine-Setup-Windows.exe"
```

On a Mac, open Terminal and paste:

```sh
shasum -a 256 ~/Downloads/Platine-Setup-Mac.dmg
```

## Report a problem

Found a security flaw, or a fake copy of Platine? Please [tell us privately](https://github.com/etherka01/platine/security/advisories/new) rather than in a public issue. Fixes go into the latest version, so please check that you have it first.

---

## En français

**[github.com/etherka01/platine](https://github.com/etherka01/platine) est le seul endroit officiel où télécharger Platine.** Elle n'est sur aucun autre site, ni dans aucune boutique d'applications. Si tu la trouves ailleurs, ou si quelqu'un t'envoie le fichier, ne l'ouvre pas : prends-la sur [la page des versions](https://github.com/etherka01/platine/releases/latest).

- **Des mises à jour signées.** À partir de la 1.20, chaque mise à jour est signée sur l'ordinateur de l'auteur, avec une clé que GitHub n'a pas. Le bouton **Mettre à jour** refuse tout le reste : un compte GitHub volé ne suffirait pas à t'envoyer une fausse Platine.
- **Un contrôle avant chaque publication.** L'installeur Windows est démonté et comparé, fichier par fichier, à ce que donne le code. Un seul octet inexpliqué, et il n'est pas publié.
- **Des outils vérifiés.** Platine se sert de yt-dlp pour trouver du son en ligne, et le garde à jour. Chaque version doit porter la signature de ses auteurs.
- **Tes fichiers restent chez toi.** Ni compte, ni publicité, ni pistage, et ta musique ne quitte jamais ton ordinateur. Platine va en ligne pour chercher des titres et des pochettes (Deezer, Apple, le serveur d'images de Spotify), récupérer du son (YouTube, SoundCloud, ou un lien que tu colles) et regarder s'il y a une mise à jour (GitHub). Elle n'envoie que ce qu'elle cherche : un titre, un artiste.
- **Aucun droit d'administrateur**, ni sur Windows ni sur Mac. Le micro ne s'ouvre que sur l'écran qui numérise les vinyles et les cassettes.

Platine n'est pas encore signée avec un certificat payant de Microsoft ou d'Apple : c'est pour cela que ton ordinateur affiche un avertissement la première fois.

**Vérifier ton téléchargement :** chaque version donne l'empreinte SHA-256 de ses deux installeurs. Compare-la à celle qu'affiche l'une des deux commandes ci-dessus. Identique : ton fichier est le bon, et personne n'y a touché.

**Une faille, ou une fausse Platine ?** [Dis-le-nous en privé](https://github.com/etherka01/platine/security/advisories/new) plutôt que dans un ticket public.

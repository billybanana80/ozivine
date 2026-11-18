<h3 align="center">Ozivine<br/>
<sup>A Download Utility for Free Australian & NZ Streaming Services</sup></h3>

<p align="center">
    <a href="https://python.org">
        <img src="https://img.shields.io/badge/python-3.9+-blue" alt="Python version">
    </a>
    <a href="https://docs.python.org/3/library/venv.html">
        <img src="https://img.shields.io/badge/python-venv-blue" alt="Python virtual environments">
    </a>
</p>

## Features

- Movies, single episodes, and TV series where supported by the service.
- Automatic manifest, PSSH, licence, and key handling where needed.
- Widevine support where required.
- Cookie, credential, and OTP login support where required by the service.
- Optional proxy support using Surfshark or NordVPN-style HTTPS proxy endpoints for Australian and New Zealand services.
- Shared list/export/download-selector behaviour across supported services.
- Batch import mode using exported episode URL text files.
- Optional quality selection with `-q/--quality` for single episode, selector-based, and batch downloads.
- Optional `-s/--subs` mode to keep manifest subtitles or save external subtitle sidecars where implemented.
- Optional `-y/--yes` mode and `download.auto_confirm` setting for unattended download prompts.
- Info and action modes for previewing streams or manually selecting available streams.
- GitHub release update checks on startup.
- Project-wide cache clearing for known token caches and temporary files.
- Supported sites: ABC iView, 7Plus, 9Now, 10, Brollie, SBS On Demand, Maori+, ThreeNow, and TVNZ.

## Requirements

- [Python](https://www.python.org/)
- [N_m3u8DL-RE](https://github.com/nilaoda/N_m3u8DL-RE/releases/)
- [ffmpeg](https://ffmpeg.org/)
- [mkvmerge](https://mkvtoolnix.download/downloads.html)
- [mp4decrypt](https://www.bento4.com/downloads/)
- Valid Widevine CDM. This is not included.

> [!TIP]
> Windows users are recommended to use PowerShell 7 in Windows Terminal for the best experience.

## Installation

1. Install Python. On Windows, tick **Add to PATH** during installation.
2. Clone the main branch or download the latest version from [Releases](https://github.com/billybanana80/ozivine/releases).
3. Place required tools inside the Ozivine folder, or add them to your system PATH.
4. Create a `wvd` folder and place your `.wvd` file inside it, or set the path to your existing `.wvd` in `config.yaml`.
5. Install the Python packages:

```powershell
pip install -r requirements.txt
```

6. Edit `config.yaml`.

Sample config:

```yaml
downloads_path: "C:/Downloads/"
wvd_device_path: "C:/Downloads/Ozivine/wvd/l3.wvd"
cookies_path: "C:/Downloads/Ozivine/cookies/cookies.txt"
update_checks: true

download:
  auto_confirm: false

credentials:
  10play: username:password
  sbs: username:password
  tvnz: user@example.com:none

proxy:
  enabled: false
  provider_order:
    - surfsharkvpn
    - nordvpn
  services:
    abciview: true
    7plus: true
    9now: true
    10play: true
    brollie: true
    sbs: true
    mplus: true
    threenow: true
    tvnz: true

proxy_providers:
  surfsharkvpn:
    username:
    password:
    server_map:
      AU: https://username:password@au-syd.prod.surfshark.com:443
      NZ: https://username:password@nz-akl.prod.surfshark.com:443
  nordvpn:
    username:
    password:
    server_map:
      AU: https://username:password@au1113.proxy.nordvpn.com:89
      NZ: https://username:password@nz136.proxy.nordvpn.com:89
```

> [!TIP]
> Clone the main branch to stay up to date:
>
> ```powershell
> git clone https://github.com/billybanana80/ozivine.git ozivine
> ```

## Proxy Support

Ozivine can route requests and downloads through a configured proxy provider. This is useful when a service requires an Australian or New Zealand IP address, or when your direct IP has been temporarily rate limited.

Surfshark VPN and NordVPN are supported out of the box. Other providers such as ExpressVPN, Windscribe, PIA, and similar services can also be added, provided they offer OpenVPN-style proxy server addresses and separate proxy/service credentials.

Proxy routing is selected automatically from the input video URL:

| Region | Services |
| --- | --- |
| AU | ABC iView, 7Plus, 9Now, 10, Brollie, SBS On Demand |
| NZ | Maori+, ThreeNow, TVNZ |

Set proxy support in `config.yaml`:

```yaml
proxy:
  enabled: true
  provider_order:
    - surfsharkvpn
    - nordvpn
  services:
    abciview: true
    7plus: true
    9now: true
    10play: true
    brollie: true
    sbs: true
    mplus: true
    threenow: true
    tvnz: true
```

Provider selection works like this:

1. If `proxy.enabled` is `false`, Ozivine uses a direct connection.
2. If `proxy.enabled` is `true`, Ozivine checks the service flag under `proxy.services`.
3. If the current service is set to `false`, Ozivine uses a direct connection for that service.
4. If the current service is set to `true`, Ozivine tries providers in `provider_order`.
5. Surfshark is used first by default if its username, password, and matching `AU` or `NZ` server URL are filled in.
6. NordVPN is used next by default if Surfshark is incomplete and NordVPN has complete details for the required region. Additional providers can be added to `proxy_providers` and referenced from `provider_order`.
7. If no complete provider is configured, Ozivine falls back to a direct connection.

Example: use proxy for New Zealand services only:

```yaml
proxy:
  enabled: true
  services:
    abciview: false
    7plus: false
    9now: false
    10play: false
    brollie: false
    sbs: false
    mplus: true
    threenow: true
    tvnz: true
```

Example Surfshark config:

```yaml
proxy_providers:
  surfsharkvpn:
    username: your_service_username
    password: your_service_password
    server_map:
      AU: https://username:password@au-syd.prod.surfshark.com:443
      NZ: https://username:password@nz-akl.prod.surfshark.com:443
```

The `username` and `password` placeholders in `server_map` are replaced automatically from the provider credentials above.

When a proxy is active, Ozivine also passes it to `N_m3u8DL-RE` with `--custom-proxy`. Printed download commands mask proxy credentials, but the real command uses the full proxy URL.

9Now uses lower downloader concurrency when a proxy is active because its HLS segment downloads can be sensitive to proxy/CDN `502 Bad Gateway` errors.

## Common Issues

### `ModuleNotFoundError: No module named ...`

The required Python packages have not been installed. Run:

```powershell
pip install -r requirements.txt
```

### `Required key and client ID not found`

The content is encrypted and a decryption module is needed. This is up to the user and is not provided by this project.

### `ConnectionError: 400/403/404`

You are most likely being geo-blocked by the service. Use a VPN or enable the proxy option.

## Credentials And Cookies

Some services require cookies or login credentials.

If a service requires cookies, use a browser extension to export cookies in `.txt` format:

- Firefox: [Export Cookies TXT](https://addons.mozilla.org/addon/export-cookies-txt)
- Chrome: [Get cookies.txt Clean](https://chromewebstore.google.com/detail/get-cookiestxt-clean/ahmnmhfbokciafffnknlekllgcnafnie)

Name the file for the service and set its path in `config.yaml`.

Example:

```yaml
cookies_path: "C:/Downloads/Ozivine/cookies/cookies.txt"
```

Service notes:

- ABC iView, 9Now, Brollie, ThreeNow and Maori+ can be used without an account.
- 7Plus requires cookies from a logged-in free account.
- 10 and SBS require login/account data.
- TVNZ requires an account email in `credentials.tvnz`. The password value is ignored, so `email@example.com:none` is fine.

## Usage

Australian or New Zealand IP access is required depending on the service. Use a VPN or proxy if needed.

Run Ozivine and paste a supported video URL:

```powershell
python ozivine.py
```

Or pass the URL directly:

```powershell
python ozivine.py "https://www.9now.com.au/paramedics/season-5/episode-10"
```

Supported service home pages:

| Service | URL |
| --- | --- |
| ABC iView | https://iview.abc.net.au |
| 7Plus | https://7plus.com.au |
| 9Now | https://www.9now.com.au |
| 10 | https://10.com.au |
| Brollie | https://watch.brollie.com.au |
| SBS On Demand | https://www.sbs.com.au/ondemand |
| Maori+ | https://www.maoriplus.co.nz |
| ThreeNow | https://www.threenow.co.nz |
| TVNZ | https://www.tvnz.co.nz |

It is not necessary to play the video in the browser to obtain the page URL.

At the end of the script, Ozivine prints the `N_m3u8DL-RE` command and asks whether you want to download.

```text
Do you wish to download? Y or N:
```

You can choose `Y` to download, choose `N` to skip, or copy the printed command and modify it yourself.

> [!TIP]
> See `N_m3u8DL-RE --morehelp select-video/audio/subtitle` for possible selection patterns.

### Download Modes

Ozivine has these modes and download options:

| Mode | Flags | Behaviour |
| --- | --- | --- |
| Auto | none | Builds the default best-quality command and asks whether to download. |
| Info | `--info` or `-i` | Shows available streams, metadata and the suggested filename without downloading. |
| Action | `--action` or `-a` | Builds a command without automatic stream selectors so `N_m3u8DL-RE` can prompt for manual choices. |
| List | `--list` or `-l` | Lists available episodes for supported show URLs and temporarily saves episode metadata while rendering. |
| Export | `--export` or `-x` | With list mode, exports episode labels and URLs to a text file in `export`. |
| Download selector | `--download` or `-d` | With supported show URLs, downloads a selected episode, season, or range by selector. |
| Batch | `--batch` or `-b` | Imports episode URLs from all text files in `export` and downloads them as one queue. |
| Quality | `--quality` or `-q` | With auto, download selector, or batch mode, selects a video height such as `720` and uses that height in the generated filename. |
| Subtitles | `--subs` or `-s` | Keeps service subtitles where implemented. This may retain subtitle tracks in the downloaded file or save an external sidecar subtitle, depending on the service. |
| Auto-confirm | `--yes` or `-y` | Automatically answers yes to download prompts for the current run. |
| Clear cache | `--clear-cache` or `-c` | Clears known cached service tokens from `config.yaml` and removes files from `temp/`. |

Examples:

```powershell
python ozivine.py "https://www.9now.com.au/paramedics/season-5/episode-10"
python ozivine.py "https://www.9now.com.au/paramedics/season-5/episode-10" -i
python ozivine.py "https://www.9now.com.au/paramedics/season-5/episode-10" -a
python ozivine.py "https://watch.brollie.com.au/apps/845/tv-shows/tv-shows/skippy/season-1/cage-of-koalas" -i
python ozivine.py "https://iview.abc.net.au/show/fisk" -l
python ozivine.py "https://iview.abc.net.au/show/fisk" -l -x
python ozivine.py "https://www.tvnz.co.nz/tvseries/grand-designs-new-zealand" -d s10
python ozivine.py "https://iview.abc.net.au/show/fisk" -d s01e03-s02e02
python ozivine.py "https://www.tvnz.co.nz/tvepisode/border-patrol-s15-e11-border-patrol" -q 720
python ozivine.py "https://www.tvnz.co.nz/tvseries/border-patrol" -d s15e01-s15e12 -q 720
python ozivine.py "https://7plus.com.au/grace-of-monaco" -s
python ozivine.py "https://10.com.au/everyday-gourmet/episodes/16/episode-45/tpv260818mjzya" -s
python ozivine.py "https://iview.abc.net.au/show/fisk" -d s01 -y
python ozivine.py -b
python ozivine.py -b -y
python ozivine.py -b -s
python ozivine.py -b -q 720 -s -y
python ozivine.py --clear-cache
```

The same flags can be entered after the URL when using the interactive prompt.

Info mode is useful for checking available resolutions, audio tracks, subtitles, keys, and the generated filename before starting a download.

Action mode is useful when you want to choose a lower resolution, alternate audio stream, or subtitle track manually. The generated filename is still based on Ozivine's default/best-quality expectation, so manually choosing a lower stream may require renaming the file afterward.

Quality mode is useful when you want Ozivine to build the download command with a specific video height, for example `--select-video res=720` instead of `--select-video best`. It is recommended to check available streams with `-i` first, because requesting a height that does not exist, such as `-q 540`, can leave N_m3u8DL-RE with no matching video stream selected. Info mode still shows the filename derived from the service metadata and available streams.

Subtitle mode is opt-in. Without `-s`, Ozivine drops manifest subtitle tracks with `--drop-subtitle all` and does not save external subtitle sidecars. With `-s`, manifest-based services use `--select-subtitle all`, while external-subtitle services save the available subtitle sidecar after a successful download.

| Service | Subtitle source | Normal download | With `-s` / `--subs` |
| --- | --- | --- | --- |
| ABC iView | External sidecar | No sidecar subtitle is saved | Saves external subtitle sidecar |
| 7Plus | Manifest | Drops subtitle tracks | Keeps/muxes manifest subtitles |
| 9Now | External sidecar | No sidecar subtitle is saved | Saves external subtitle sidecar |
| 10 | External sidecar | No sidecar subtitle is saved | Saves external subtitle sidecar |
| SBS On Demand | External sidecar | No sidecar subtitle is saved | Saves external subtitle sidecar |
| Brollie | Manifest | Drops subtitle tracks | Keeps/muxes manifest subtitles |
| Maori+ | Manifest | Drops subtitle tracks | Keeps/muxes manifest subtitles |
| ThreeNow | Manifest | Drops subtitle tracks | Keeps/muxes manifest subtitles |
| TVNZ | Manifest | Drops subtitle tracks | Keeps/muxes manifest subtitles |

Auto-confirm mode is useful when you want Ozivine to run without the final `Y/N` prompt. Use `-y` for a single run, or set `download.auto_confirm: true` in `config.yaml` to make it the default. This also confirms download selector queues, so check the URL, selector, save path, proxy, and quality options carefully before enabling it globally.

Update checks are enabled by default with `update_checks: true` in `config.yaml`. On startup, Ozivine checks the latest GitHub release for `billybanana80/ozivine` and prints a notice only when a newer version is available. It does not warn for unreleased master branch pushes.

List mode is currently available for SBS, ABC iView, 7Plus, 9Now, 10, Brollie, Maori+, ThreeNow, and TVNZ. It accepts supported show URLs and prints a season tree with episode watch URLs.

Export mode applies to all supported list-mode services. It writes a plain text file named like `tvnz_border-patrol_export_20260717_120033.txt`, `brollie_skippy_export_20260717_120033.txt`, `mplus_ahikaroa_export_20260717_120033.txt`, or `abc_fisk_export_20260717_120033.txt` into the `export` folder.

Batch mode imports episode URLs from every `.txt` file in the `export` folder, removes duplicate URLs, shows the source file counts, and then downloads the imported URLs as one queue. Without `-y`, Ozivine asks once before starting the queue. With `-y`, it starts immediately. Batch mode can also be combined with `-s` to keep subtitles and `-q` to apply the same quality selector to every imported episode.

Download selector mode is currently available for ABC iView, 7Plus, 9Now, 10, Brollie, SBS, Maori+, ThreeNow, and TVNZ. Selectors must use lowercase or uppercase season/episode formatting: `s01e01`, `s2026e01`, `s01`, or `s2026`. Episode ranges such as `s01e03-s02e02` and season ranges such as `s01-s03` are also supported. Whole-season and range selectors ask once before downloading the queued episodes. 9Now selector downloads ignore clip items and queue standard episodes only.

## Clear Cache

The clear-cache option is project-wide and does not require a service URL:

```powershell
python ozivine.py --clear-cache
```

It removes:

- known cached token entries from `config.yaml`, currently `sbs.cache`, `10play.cache`, `7plus.cache`, and `tvnz.cache`;
- files and folders inside `temp/`.

It does not remove:

- service credentials;
- browser cookies;
- downloaded media;
- exported episode lists;
- Python `__pycache__` folders.

Python `__pycache__` folders contain bytecode files automatically created by Python when modules are imported. They are safe to delete manually, but they are not Ozivine service caches and Python will recreate them as needed.

## TVNZ OTP Login

TVNZ uses an email OTP login flow. Set your TVNZ account email in `config.yaml`:

```yaml
credentials:
  tvnz: user@example.com:none
```

On the first playback request, Ozivine sends an OTP code to that email address and prompts you to enter it. The resulting tokens are cached under `tvnz.cache` in `config.yaml`; future runs reuse or refresh that cache automatically. If TVNZ auth gets stale, run `python ozivine.py --clear-cache` to remove the cached tokens and trigger a fresh OTP login next time.

## Disclaimer

1. This project is purely for educational purposes and does not condone piracy.
2. RSA key pair required for key derivation is not included in this project.


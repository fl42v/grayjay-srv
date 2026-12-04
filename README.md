# changes made:
- applied PRs:
  - [990](https://github.com/futo-org/Grayjay.Desktop/pull/990) -- mark as watched;
  - [914](https://github.com/futo-org/Grayjay.Desktop/pull/914) -- [slow af] `<C-c>` support;
  - [525](https://github.com/futo-org/Grayjay.Desktop/pull/525) -- [bugged] enqueue opens mini-player when no video is playing;
  - [911](https://github.com/futo-org/Grayjay.Desktop/pull/911) -- add watch progress to some pages;
  - [1000](https://github.com/futo-org/Grayjay.Desktop/pull/1000) -- don't unload pages when maximizing/minimizing the player (keeps scrollback position);

- other changes:
  - add `--host=$host` and `--port=$port` cmdline options for easier self-hosting (also applicable to `--headless`, not only `--server`);
  - change default subscription page filters to `media` only (hide watched, lives and other trash by default);
  - add watch progress and filters to channel pages (videos tab only, may break some plugins);
  - add next/previous buttons to the video player (playlist navigation only so far, no auto-enqueue from recommendations);
  - fucking ask before closing the minimized video, at least with `<Esc>`

## observed bugs / bad ux to investigate
- scrolling sucks ass everywhere except the player view. Arrow keys don't work at all, and vimfx' j/k only work if you press either before the page fully loads or toggle some script on/off in the devtools. Mb related to keyboard handling.
- many onclick events are handled not by the elements themselves but rather by #root => can't trigger those with vimfx [inconsistent :/]. I fucking hate modern webdev practices.
- if the "watched = false" filter is applied when everything is watched, no new content loads (both channel and subscriptions pages);
- "watched = false" sometimes requires toggling off and on again (not re-applied on progress being updated?);
- the state of filters (what's active) and sidebar (opened/collapsed) is not stored;
- [pr: 525] the player 't actually open, yet the vdoesnideo itself starts playing;
- the home page is basically useless but is active by default;
- can't open a video in new tab;
- sidebar's "new window" is useless in headless/server mode;
- cast icon is shown despite cast being off in settings;
- no tooltips whatsoever;
- queue doesn't survive page reloads;
- no subscription import/export
  - import can be handled externally when running in headless/server mode with smth like
    ```nushell
    open newpipe_subscriptions_202612012044.json
      | get subscriptions
      | get url
      | each {
        str replace ":" "%3A"
          | str replace --all "/" "%2F"
          | http get $'http://127.0.0.1:40800/subscriptions/Subscribe?url=($in)'
      }
  ```
- subscription group/channel selection made harder by one-line + scrolling layout, i'd rather it was a grid

## using on nixos
add the following overlay:
```nix
(final: prev: {
  grayjay = (prev.grayjay
    .overrideAttrs (_: {
      src = prev.fetchgit {
        url = "https://github.com/fl42v/grayjay-srv.git";
        rev = "ac2038530b04ea2d6d3f21b22e25353db8c56547";
        hash = "sha256-SjFnAM5zn6EGx/7LKA2DrcwXMWIvU21adRbbCy1N8K0=";
        fetchLFS = true;
        name = "source";
      };
    })
  );
})
```
> Note: `overlay` is important here, 'cause `grayjay-frontend` and `grayjay-libcurlshim` `inherit (grayjay) src`. You can technically `override`/`overrideAttrs` all 3 of them, tho, if you so choose.

# Grayjay Desktop
Grayjay is a multi-platform media application that allows you to watch content from multiple platforms in a single application. Using an extendable plugin system developers can make new integrations with additional platforms. Plugins are cross-compatible between Android and Desktop.

FUTO is an organization dedicated to developing, both through in-house engineering and investment, technologies that frustrate centralization and industry consolidation.

For more elaborate showcase of features and downloads, check out the website.
Website: https://grayjay.app/desktop/

**NOTE for MacOS Users:** Our Apple signing/notarization is not entirely done yet, thus you have to run the following command once to run the application.
```
xattr -c ./Grayjay_osx-arm64.app

```
or
```
xattr -c ./Grayjay_osx-x64.app
```


### Home
Here you find the recommendations found on respective applications.

![Home](https://gitlab.futo.org/videostreaming/Grayjay.Desktop/-/raw/master/imgs/home.PNG)


### Sources
Here you install new source plugins, change which sources are used, or configure your source behavior.

![Sources](https://gitlab.futo.org/videostreaming/Grayjay.Desktop/-/raw/master/imgs/sources.PNG)

### Details
Here is an example of what the video player looks like, we support various views so that you can view the video how you like. By default we show a theater view that becomes smaller when reading comments, while not entirely hiding it.

|  |  |
|--|--|
| ![Details 1](https://gitlab.futo.org/videostreaming/Grayjay.Desktop/-/raw/master/imgs/detail1.PNG) | ![Details 2](https://gitlab.futo.org/videostreaming/Grayjay.Desktop/-/raw/master/imgs/detail2.PNG) |

### Downloads
Grayjay also supports downloads, allowing offline viewing of videos, as well as exporting them to files usable outside of Grayjay.

![Downloads](https://gitlab.futo.org/videostreaming/Grayjay.Desktop/-/raw/master/imgs/download.PNG)

### Channel
![Channels](https://gitlab.futo.org/videostreaming/Grayjay.Desktop/-/raw/master/imgs/channel.PNG)


### More..
Grayjay Desktop has way more features than this, but for that, check out the website or download it yourself!



## NixOS config

Below a NixOS configuration in case you like to use Grayjay on NixOS.
```
(pkgs.buildFHSEnv {
  name = "fhs";
  targetPkgs = _: with pkgs; [
    libz
    icu
    libgbm
    openssl # For updater

    xorg.libX11
    xorg.libXcomposite
    xorg.libXdamage
    xorg.libXext
    xorg.libXfixes
    xorg.libXrandr
    xorg.libxcb

    gtk3
    glib
    nss
    nspr
    dbus
    atk
    cups
    libdrm
    expat
    libxkbcommon
    pango
    cairo
    udev
    alsa-lib
    mesa
    libGL
    libsecret
  ];
}).env
```


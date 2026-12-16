# obscura

Obscura is a DayZ anti-cheat mod that counters texture LOD bias tweaks that can make grass and other ground cover disappear.

**Tested on DayZ 1.30.164.484** with Obscura as the only mod on the server and client. The overlay stayed invisible at default texture LOD bias and turned solid white at +3.5 in the test setup.

## How it works

Obscura keeps a fullscreen overlay active on the client. It's invisible at default bias and turns solid white when a coarse enough texture mip is selected. The threshold varies by resolution and rendering settings. The mod does not ban players or report detections to the server.

![Earlier gameplay captures showing progressively less grass at higher texture LOD bias, alongside an illustration of Obscura's white overlay](screenshots/obscura-comparison.jpg)

The gallery uses earlier gameplay screenshots for illustration. If the overlay appears at default bias, please report your resolution, GPU, and driver version in an issue.

## Install

This repository contains source code. Build `@obscura` with DayZ Tools (AddonBuilder), or install the packaged mod from [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3857140039) if you have access to the listing.

### Server

1. Add `@obscura` to your server's `-mod` list.
2. Copy the build's `obscura.bikey` from `@obscura/keys/` into the server's `keys/` folder. If you're updating from an older test build, replace the old copy with the public key bundled with the new build.
3. Set `verifySignatures = 2` in `serverDZ.cfg`.

### Client

Enable `@obscura` in the DayZ Launcher or DZSA before joining a server that requires it.

## Feedback

[Report a bug](https://github.com/adelasia/obscura/issues) or [start a discussion](https://github.com/adelasia/obscura/discussions).

[Captcha](https://github.com/adelasia/captcha) is a separate, optional companion mod. It was not part of this test.

## License

[CC BY-NC 4.0](LICENSE.txt), by adelasia. Forks and redistributions must credit adelasia and comply with the license.

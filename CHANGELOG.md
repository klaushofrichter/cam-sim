# Changelog

## Unreleased

## v2026.12.28.1

## v2026.12.22.1

## v2026.12.14.1

## v2026.12.08.1

## v2026.11.30.1

## v2026.11.23.2

- Internal clean-up, no change to any camera, ONVIF, RTSP, Baichuan or control answer: a few duplicated helpers folded into the ones the code already has.

## v2026.11.23.1

- CI (internal): the full dependency audit no longer allows the picomatch advisory GHSA-fc5q-39xc-vjpf. GitHub withdrew it on 2026-11-18; the `ip` advisory (dev-only, via the tests' FTP server) stays the only exception.

## v2026.11.17.1

- CI (internal): the full dependency audit allows the picomatch advisory GHSA-fc5q-39xc-vjpf (a slow pattern match, high), which reaches cam-sim only through the build and test tools (vite, vitest) and has no fixed release yet; Klaus approved it on 2026-11-17. The production audit still has no exceptions, and the gate fails again once a picomatch release or a fix appears, so the exception gets removed.
- Internal clean-up, no change to any camera, ONVIF, RTSP, Baichuan or control answer. Choosing a video or a sequence reads each video's length with far fewer disk reads and only once per video (no rescan when the same videos are chosen again), so open live viewers no longer stutter while a long sequence is chosen. A PTZ camera's SD pipeline no longer rewrites its position overlay every second while the camera stands still.

- Video sequences: a Snap or web picture taken just as the sequence switched videos could be remembered under the other video's name and shown again later while that other video played (until the picture changed); the picture and its name now come from the same video.

## v2026.11.14.1

- E1 Outdoor Pro: `GetPtzCurPos {PtzCurPos: {channel: 0}}` answers the pan/tilt/zoom/focus position (`Ppos`, `Tpos`, `Zpos`, `Fpos`) as the real E1 does (measured 2026-11-14); a plain `{channel: 0}` is still refused with `-1`. `ToPos` now takes time instead of jumping: pan, tilt and zoom travel at their rates (zoom 7 → 20 in about 1 s at speed 32, the camera took 0.9 s), and the Simulator page shows it moving until it arrives. A `ToPos` that keeps the zoom no longer refocuses, so a focus set by hand stays (measured); one to another zoom refocuses as before.

- Internal clean-up, no change to any camera, ONVIF, RTSP, Baichuan or control answer, and the faults behave as before. Live FLV viewers cost less: a looped or sequence tag no longer copies its whole video payload per viewer, and a video's tag list is filtered once instead of once per viewer. A cached Snap or web picture no longer reads the picture file from disk on every poll.

- Video sequences use far less memory: choosing one no longer loads every video's live streams (a video's length is read from its file without loading it), and a stream is loaded only when someone watches it. A sequence of 32 camera-sized videos OOM-killed cam2. A sequence whose live streams total more than 384 MB is refused with 409 `too_large` (about five 60 s camera-sized videos).
- Video sequences: live viewers of the sub and ext streams stay on the sequence clock; before, they drifted from it a little on every loop.
- Video sequences: a recording made at the moment the sequence switches videos names one video with that video's sizes (before, it could take its sizes from the video before).
- Video sequences: a refusal because of missing or unreadable files names the video that failed, not the first one, and a refused video or sequence no longer keeps what it read in memory.
- FTP: clips, pictures and `TestFtp` files are named after the camera's current name, so after `SetDevName` they carry the new name like `GetDevInfo` and the OSD (before, the start-up name). Not measured on a real camera, which holds a single name.
- SD card: after old recordings were deleted (retention) and the simulator restarted, new recordings could get ids still in use; ids now continue after the highest one.

## v2026.11.09.2

- RTSP: when another program takes MediaMTX's loopback port between cam-sim picking it and MediaMTX binding it, cam-sim starts MediaMTX again on a new port (up to three tries) instead of failing with "MediaMTX exited during start".
- Power-off ends a detection in progress at once and silently: no ONVIF "detection off" notification fires after the camera is off (a camera that is off sends nothing), and after power-on `GetMdState`/`GetAiState` read no detection. Before, the detection's timer still ran and fired after power-off (cam-sim#83).
- A new seed set, `recent` (`CAMSIM_SEED_CLIPS=recent`, `POST /sim/api/recordings/seed {"clips":"recent"}`, `createCamSim({ seedClips: 'recent' })`): the six demo recordings, but never in the future. Today's four keep their kinds, order and lengths and are moved into the part of today gone by, ending at least a minute ago (from 17:47:05 on they are the `demo` times); in the first 11 minutes after midnight the whole set is a day earlier. `recentClips(hhmmss)` is exported. `demo` is unchanged (cam-sim#92).
- Simulator page, video list: a single checked video (or the test pattern) says "playing now", like the playing video of a sequence (it said "showing"). Rows no longer dim while a change is on its way (the checkboxes are still disabled then), a second click while one is on its way is ignored, and "The video list could not be loaded." goes away with the next good load instead of staying until the next change (cam-sim#154).
- Video sequences: a sequence's list files are removed 5 s after a switch away instead of at once, so a publisher or the SD pipeline started just before the switch still reads its list; a list written after that goes the same way (cam-sim#154).
- RTSP and ONVIF sign in against the current camera users: a user added, changed or deleted with `AddUser`/`ModifyUser`/`DelUser` applies there at once, as on the real camera (measured on a CX820; before, both used the start-up user list). `ModifyUser` takes the new password from `newPassword` only, as the camera does; a `ModifyUser` with `password` instead answers 200 but leaves the user unable to log in, the old password included, which is what the CX820 does (cam-sim#105).

## v2026.11.09.1

- Stopping the simulator (`createCamSim().stop()`) also clears the timers that end a detection, so no detection event fires after it (cam-sim#106).
- A process that exits without stopping the simulator (`process.exit`, an uncaught error, a test worker ending) now kills MediaMTX and the RTSP publishers instead of leaving them running (cam-sim#70). The unit tests' global setup also kills MediaMTX/ffmpeg publishers orphaned by an earlier aborted run (killed by a signal).
- Video sequences: when the first video has no codec key, the refusal names it once (`a can't be played in a sequence: its codec setup is unknown`), not as incompatible with itself. A library video whose first frame lacks a parameter set now fails its preparation instead of getting a key built from an empty one.
- Scripts: `library-normalize.sh` pads the source's audio, so a source whose audio ends before its video is no longer cut short, and it works with `CDPATH` set.

## v2026.11.06.1

- Video sequences: several compatible library videos play one after another, looped, seamlessly in live view (FLV, RTSP, snapshots, SD recordings). Choose them with the Simulator page's checkmarks, `PUT /sim/api/video {"ids":[...]}` or `CAMSIM_VIDEO=a,b,c`; `GET /sim/api/videos` adds `sequence`, `playing` and a `compat` key per video. Only videos with identical encoder parameter sets combine (409 `incompatible` otherwise). RTSP and SD need ffmpeg 6.1 or newer.
- Scripts: the encode recipe moved to `scripts/lib/recipe.sh` (same output as before) and `scripts/library-normalize.sh <folder>` re-encodes a video with it so it combines with the MEVA clips. `library-meva.sh` honours `LIBRARY_OUT`.
- Library videos use less memory while they are prepared: the main copy is decoded with one ffmpeg thread (snapshot, ext stream), and `main.flv` is written tag by tag instead of from one buffer of the whole file. A camera-sized 60 s pair (4512×2512 H.265) OOM-killed cam2 at its 512Mi limit; preparing one still peaks around 400 MB, so cam2's limit goes to 1Gi.
- Docs: credits for third-party library videos (README *Video library* and THIRD_PARTY_NOTICES), for four clips from the MEVA dataset (CC BY 4.0), and `scripts/library-meva.sh`, which downloads and builds them into `library/` in the RLC-1224A's formats. The videos themselves stay out of the repository.
- `scripts/capture-clip.py` reaches cameras through an SSH tunnel: `CAMERA_HOST`, `CAMERA_HTTPS_PORT`, `CAMERA_RTSP_PORT` and `CAMERA_CA_FILE` (a site CA), besides `CAMERA_TLS_NAME`.

## v2026.11.03.1

- The CX820 serves its third live stream, `ext` (the Reolink app's *Balanced*, measured 2026-11-03): H.264 896×512 at 15 fps on FLV `channel0_ext` only (with a login token, like main and sub), for the test pattern and library videos. As on the real camera, RTSP has no ext stream: `h264Preview_01_ext`, `Preview_01_ext` and `h265Preview_01_ext` answer DESCRIBE with 404 Stream Not Found (on every model). `GetEnc` still lists only main and sub.
- CX820: `/flv` answers with RTMP off (`rtmpEnable` 0), as the real camera does (measured 2026-11-03: port 1935 refused, FLV served). The RLC-1224A still needs RTMP on for `/flv` (measured earlier).
- The E1 Outdoor Pro, whose ability also says main + ext + sub, is assumed to behave like the CX820 in all of the above (not measured). The RLC-1224A has no ext: FLV `channel0_ext` is closed.

## v2026.11.02.5

- Dependency updates only.

## v2026.11.02.4

- The RLC-1224A's and CX820's encoding ranges are the real ones (measured 2026-11-02): RLC-1224A main 4512×2512, 3840×2160, 2560×1440 or 2304×1296 in H.265 or H.264, sub 896×512 only; CX820 main 3840×2160 in H.265 only, 2560×1440 and 2304×1296 in H.264 only, sub 640×360 only.
- After a `SetEnc` that changed the streams, the camera restarts, as all three real models do (measured 2026-11-02: offline, back 40–75 s later with the change): 60 s with `CAMSIM_SPEED=real`, 1 s fast, `CAMSIM_ENC_RESTART_MS` (or `createCamSim({encRestartMs})`) sets it, `0` turns it off.
- RTSP: the E1 Outdoor Pro's and RLC-1224A's DESCRIBE answers carry no `sprop-parameter-sets` (no fmtp line for video), as the real cameras' (measured 2026-11-02); the CX820's still do. The E1's SDP has its `a=tool` line.

## v2026.11.02.3


- `GetEnc` with `action: 1` answers `initial` and `range`, and `SetEnc` changes the streams: size, frame rate, codec, bit rate, GOP and profile, checked against the range (`-4` and no change outside it). RTSP follows at once: a changed stream is re-encoded at the new size and frame rate, and its readers drop and reconnect. `Snap` follows the main size, the SD pipeline the sub size and frame rate. The E1 Outdoor Pro's range is the captured one (its sub is 640×360 only); the RLC-1224A's and CX820's were not captured and offer their own sizes only, with the E1's frame rate and bit rate lists. In process, `createCamSim({encRange})` sets another range (tests).
- E1 Outdoor Pro: the sub stream has no aspect ratio in its H.264 VUI, as the real E1's (measured); like the camera's, it is coded 640×368 and cropped to 640×360.

## v2026.11.02.2


- E1 Outdoor Pro: the Baichuan download (cmd 8) is refused with 400, no body, for every recording, as the real E1 does (measured 2026-11-02: refused within about 0.5 s for a file its Search lists). HTTP `Download` serves the same files whole (`200 video/mp4` with Content-Length), as the E1's own web UI offers them (not yet measured over the API). The RLC-1224A and CX820 keep serving cmd 8.

## v2026.11.02.1

- E1 Outdoor Pro: recording file names now look like the real camera's (measured 2026-11-02): `RecS03_20261102_065854_065924_2B14808_B2B5F.mp4`, name version 03, no `0_` field and 7-digit flags (`2B14808` sub, `6728828` main for motion). The RLC-1224A and CX820 keep their names.

## v2026.10.31.1

- E1 Outdoor Pro: `SetPtzPreset` with a name that has a leading or trailing space or two spaces in a row answers 200 and changes nothing, like the real camera (measured 2026-10-31).

## v2026.10.30.4

- E1: the focus follows the zoom, as the real E1's autofocus does (#114): `ZoomInc`/`ZoomDec` (while running too), `ToPos` and `ZoomPos` set the focus from the zoom (measured: zoom 7 → 26 took the focus 49 → 81; `ToPos` to zoom 20 gave about 77; the mapping in between is not measured exactly). `GetZoomFocus` and `/sim/api/ptz` show it. A focus set by hand stays until the next zoom.
- E1: snapshots asked for during a move no longer start one ffmpeg each (#114): at most one runs per camera, and requests that arrive meanwhile share its picture.
- `Snap` answers at the main stream's size, as the camera does (#126): 4512×2512 on the RLC-1224A, 3840×2160 on the CX820 and E1 (their `GetEnc`), the fixture picture scaled up (cached per video and position). Before, it was the sub size (896×512 / 640×360). The web UI's snapshot stays at the sub size.

## v2026.10.30.3

- `SetTime` (`{Dst, Time}`, whole objects), as measured on the real E1 2026-10-30 (`reference/E1-Outdoor-Pro/time-exchanges.json`), on every model: the camera's clock moves to the given date and time and runs on from there, and the zone (`timeZone`, seconds west of UTC), the DST rule and the formats are stored; `GetTime` reports them. A value out of range (`timeZone` outside −46800…43200, …) answers `-4` "param error" and changes nothing. `GetTime` with `action: 1` adds the camera's `initial` and `range`. A reset goes back to `CAMSIM_TZ` and the simulator's clock; file names, Search and events keep `CAMSIM_TZ`. `SetTime` counts in `setCalls` and follows the `settings.fail` / `settings.ignore` faults.

## v2026.10.30.2

- E1: a `ZoomInc` or `ZoomDec` while a zoom runs (no `Stop` since), in either direction, now answers `-13` "set config failed" and the running zoom goes on, as the real E1 does (measured 2026-10-30, `reference/E1-Outdoor-Pro/ptz-zoom-overlap.json`). Moves and focus are still accepted mid-motion, and a zoom after a move, a focus or a `Stop`.

## v2026.10.30.1

- A third camera model: `CAMSIM_MODEL=E1-Outdoor-Pro` (in process `createCamSim({ model: 'E1-Outdoor-Pro' })`) answers as a Reolink E1 Outdoor Pro, a pan/tilt/zoom camera, from captures of the real E1 (firmware v3.1.0.5714, `reference/E1-Outdoor-Pro/`): its DevInfo (`WIFI_SOLO_IPC`, wifi 1), GetEnc (4K H.265 main at 20 fps, 640×360 sub, audio on), GetAbility (PTZ permitted), settings (60×33 areas, Isp and WhiteLed values). What was not captured follows the CX820. The default stays `RLC-1224A`, unchanged. See the README's Camera models.
- PTZ commands on the E1 (only on models whose ability grants `ptzCtrl`; the RLC-1224A and CX820 still answer them `-9`): `PtzCtrl` (moves, `Stop`, zoom, focus, `ToPos`), `StartZoomFocus`, `GetZoomFocus`, `GetPtzPreset` / `SetPtzPreset` (64 slots, ids 0–63), `GetPtzGuard`, `GetPtzCheckState`, `GetAutoFocus`, `GetPtzPatrol`, and the captured refusals of `GetPtzCurPos`, `GetPtzTraceSection` (`-1`), `GetPtzTattern`, `GetPtzSerial` (`-12`). A virtual pan/tilt/zoom/focus moves at the given speed until `Stop`, with the measured limits and errors. See the README's PTZ section.
- Control API: `GET /sim/api/ptz` shows a PTZ model's virtual position, running move and saved presets (404 `no_ptz` on the fixed models); `POST /sim/api/reset` takes `ptz` (an empty body clears it too). The package exports the type `PtzView`; in process `sim.engine.ptz?.view()`.
- The E1 draws its PTZ position (`PAN x TILT y ZOOM z`) in the middle of snapshots (Snap and the web UI) and, while the SD pipeline is on, of live SD. The RLC-1224A and CX820 pictures are unchanged.
- The faults `settings.fail` and `settings.ignore` now also cover `SetPtzPreset` (name it in `cmds`), which also counts in `setCalls`.
- `scripts/sync-secrets.sh` no longer creates `cam2-camera-credentials`: the `cam2-cert-push` CronJob that used it is gone. cam2's certificate comes from the cluster cam-proxy's site CA (`cam2.cluster.internal`), and `cam2.skylar.technology` is retired (README updated).

## v2026.10.25.1

## v2026.10.20.1

- A second camera model: `CAMSIM_MODEL=CX820` (in process `createCamSim({ model: 'CX820' })`) answers as a Reolink CX820, from read-only captures of the real camera (cam4, firmware v3.2.0.5316, `reference/cx820/`): its DevInfo, GetEnc (4K H.265 main at 25 fps, 640×360 sub), GetAbility, settings (120×67 areas, Isp and WhiteLed keys), GetUser without CurUser, GetWhiteLed's `initial`/`range`, the FTP user and password masks (`c**4`, 11 stars), record file flags, and on Baichuan its nonce reply (`sigV3`), login reply and push timing. The test pattern and converted videos follow its sub size and frame rates. The default stays `RLC-1224A`, unchanged. See the README's Camera models.

## v2026.10.13.1

## v2026.10.05.1

- New fault `cert.ignoreImport` (optional `count`): `ImportCertificate` answers `{rspCode:200}` and installs nothing, even over the factory certificate, as the firmware does over an installed certificate. For cam-proxy's certificate push and its fallback to the camera's own certificate.
- New `GetNtp` / `SetNtp` (`{Ntp:{enable,interval,port,server}}`), a settings object like the others (whole-object Set, stored, survives reboot). Not measured on the RLC-1224A yet: the Reolink API document's shape and factory values (`pool.ntp.org`, 1440 min, port 123) until cam-proxy's P4 measurement. A settings file written before this keeps working (factory `Ntp`, no `settings_file_invalid` warning).

## v2026.10.03.5

- Camera name, as measured on cam1 (2026-10-03): new `GetDevName` / `SetDevName` (`{DevName:{name}}`; `action: 1` adds `initial` and `range` `{maxLen:31,minLen:0}`). `GetDevName`, `GetDevInfo.name` and the OSD's `osdChannel.name` are now one value: `SetDevName` or a whole-object `SetOsd` with a new name changes all three. Before, `GetDevInfo.name` stayed `CAMSIM_NAME` whatever the OSD said, and `GetDevName` answered `-9`.
- The camera's name rules for both `SetDevName` and `SetOsd`: 1–31 characters of ASCII letters, digits, space and `- ( ) + = [ ] { }`, no leading or trailing space. A refused character, a non-ASCII letter, an outer space or the empty name answers rspCode `-54` (before: accepted, or `-56` for control characters); longer than 31 `-56`. A refused name keeps the old one.
- The name is stored with the settings (survives reboot, power cycle and a restart with `CAMSIM_DATA_DIR`); a settings reset brings back `CAMSIM_NAME`. A `SetOsd` without `osdChannel.name` keeps the name (before, a partial `SetOsd` emptied it at the next reboot).
- The SD pipeline draws the new name, and the web UI's top bar and Settings page follow a rename made over the camera API (the control stream sends `state` again when the name changes; `/sim/api/state` and `/sim/api/settings` report the current name).

## v2026.10.03.4

- Code cleanup across the repo (shared helpers, dead code and unused exports removed, local-time formatters built once per zone); no change to what the camera answers or when.

## v2026.10.03.3

## v2026.10.03.2

- README: a Related repos section (cams, cam-proxy, cam-proxy-pi-display); cam2's Baichuan port is on its Service (the README said it wasn't yet); the status names the SD pipeline and Baichuan; the web UI's drawer footer.
- `GET /healthz` also reports the build's version: `{"ok":true,"version":"2026.10.03.2"}` (`dev` outside a release image).
- Releases: the deploy waits until cam2's `/healthz` serves the version it just built, and the release notes quote the checks under "Verified at release" (rollout, served version, control API answering 401 without its token, when and by which run).
- CI: `npm audit` at `high` now blocks for dev dependencies too. The one exception, by advisory id, is `.github/audit-allowlist.json`: GHSA-2p57-rm9w-gvfp (`ip` via ftp-srv, the tests' FTP server, no patched release). The gate fails when that advisory disappears, changes or a new `ip` release appears, so the entry gets removed.
- Dev dependencies: ftp-srv's `uuid` is overridden to ^11.1.1 (was 3.4.0, GHSA-w5hq-g745-h8pq).

## v2026.10.03.1

- Web UI navigation works like cams and cam-proxy: on desktop the sidebar shows icons and labels and "Collapse" shrinks it to icons (remembered per browser); on phones (767 px and narrower) the icon rail is gone and a hamburger at the top left opens the menu as a drawer over the page. Its footer has what the phone top bar leaves out (model, firmware and serial), the theme toggle and Sign out. The drawer closes on navigation, Back or Forward, a tap outside, the close button, Escape or Sign out, and gives focus back to the hamburger. The phone top bar stays on one row: hamburger, logo, camera name and power state. The nav items are hash links (`#/live`, …, as before), so they open in a new tab.

## v2026.10.02.2

- Baichuan: new state counter `baichuanStops` (every cmd 9 after a login, running download or not), next to `baichuanDownloads` and `droppedBaichuanDownloads`. It resets with the other history counters.
- Baichuan: at most 20 connections are held over the 12-session limit; the next one is reset at once, so a client opening thousands can't exhaust the simulator's file descriptors (before, each was held until its first message or 12.5 s).
- A `listen()` that fails to bind (port in use) now closes the listeners it had already opened (camera HTTP/HTTPS, control, ONVIF, Baichuan) before it rejects. The simulator is not usable afterwards; create a new one.
- `CertificateClear` and `ImportCertificate` take effect (camera offline, sessions revoked, new certificate) before the reply is sent, not on its `finish` event. A client reading the state right after the reply could see the old state before.
- README: a running Baichuan download keeps its session alive, measured on the real camera on 2026-10-02 (a 9 MB main file read throttled for 77.6 s, no drop).
- Tests: issue #57's four flaky tests now report the failing response; the ONVIF digest test uses a fixed nonce and time; timing bounds that failed under load are wider; the sync-secrets test no longer fails when the random token contains "PAT"; new tests for split headers (19/23 bytes), a bad magic mid-stream and `bcXor`'s byte offset.
- `GetFtpV20` returns the FTP `userName` masked like the real camera (first two characters, `**`, last two: `camera` -> `ca**ra`; measured on the Pi 2026-10-02); names under 5 characters stay as they are. `SetFtpV20` and `TestFtp` keep the full name, and the stored value is unchanged. A client that reads the Ftp object and writes it back whole now sends the masked name, as it would to the real camera.

## v2026.10.02.1

- Baichuan server on the camera's TCP port 9000 (`CAMSIM_BAICHUAN_PORT`), as measured on the RLC-1224A (`reference/rlc-1224a/baichuan/`):

## v2026.10.01.1

- FLV sub goes back to the looped video at once when the SD pipeline switches off; a client that had joined mid keyframe group paused for up to 4 s.
- Simulator page, SD pipeline card: the durations stop at `CAMSIM_PIPELINE_MAX_MIN` (the state has a new `pipelineMaxMin`), the choice starts at the maximum when that is below 60 min, the switch shows off again when a switch-on is refused, and it says it is waiting for the camera, not starting, while the camera is off.
- `POST /sim/api/pipeline` answers 400 for `{"minutes": null}`; only a missing value means 60.
- `POST /sim/api/pipeline` without a font now answers `{"on":true,…}`; the switch-off with the font error follows a moment later in the state and as an SSE `pipeline` event (it answered `{"on":false,"error":…}` at once before).
- SD pipeline: Sets that don't change what it draws (`SetRec`, `SetFtp`, …) no longer restart it, and a new camera name shows without a restart, so RTSP sub readers aren't cut for them. A failing RTSP output now counts as a pipeline failure (restart once, then off with the error) instead of leaving RTSP sub without a publisher. A font folder or `TMPDIR` path with `:`, `'`, `\`, `[`, `]`, `,` or `;` works. A new switch-on gets its own restart after a failure, and a missing `ffmpeg` switches it off with an error instead of leaving it stuck.

## v2026.09.30.2

- Recordings follow the camera's 4 s keyframe grid (measured on cam1, 37 back-to-back clips): a clip starts one step before the detection and ends at the first step after its post-record, and may start up to 4 s before the previous one ended. The FTP picture is named at the detection, 4 s after its clip. Clip names and lengths shift by up to 4 s from before.

## v2026.09.30.1

- The FTP picture (`.jpg`) is named after the event that started the recording, 4 s after the clip's name with pre-record on, like the camera (measured 2026-09-30); it was named like the clip. README: how recordings cover several events and end `postRec` after the last one.
- The manual light reports its new state late, like the camera (measured 2026-09-30): `GetWhiteLed` shows the new `state` about 1 s after switching on and 3 s after switching off; a newer write, a reboot or a factory reset replaces a switch still pending.

## v2026.09.29.3

- `SetWhiteLed` accepts only the numbers 0 and 1 for `state`, the manual light switch, and answers `-56` otherwise, like the real camera (measured 2026-09-29).

## v2026.09.29.1 – v2026.09.29.2

- SD pipeline: an optional, time-limited re-encode of the live SD stream (FLV and RTSP) with the camera's name, date and time, watermark and flip/mirror (`POST/DELETE /sim/api/pipeline`, the Simulator page). Off by default; the main stream, snapshots and recordings are unchanged. New settings `CAMSIM_PIPELINE_MAX_MIN` and `CAMSIM_FONT_DIR`; the image adds `font-dejavu`.

- Search answers like the real camera (measured 2026-09-29): only the start day is searched, from the start to the end time of day; `Status` lists only months with recordings and is added to clips searches; empty keys are left out; `onlyStatus` with reversed months answers `-64`.
- README: image settings (day/night, rotation, mirroring, lights) are stored but don't change the video.

- `GetDevInfo.simulator` carries the build's version (`cam-sim <APP_VERSION>`), so cams can show which cam-sim a camera is.
- `GetDevInfo` answers `simulator: "cam-sim"` (the one field the real camera
  doesn't send), so clients can label the camera as simulated.

- `rtsp.refuse` only turns new RTSP readers away; connected readers keep
  watching (`rtsp.reset`, offline and RTSP off still cut them).

## v2026.09.27.2

- Named test states (#23): `POST /sim/api/actions/clear` (content only) and
  `POST /sim/api/actions/factory-reset` (everything back to the factory state,
  then a reboot), with buttons on the Simulator page.
- The sub stream (test pattern and library videos) has a keyframe every 4 s,
  as on the camera and in its `GetEnc` gop (#24); the fixture and library
  caches rebuild once.
- FTP upload follows the real camera's session (#25): CWD per folder with MKD
  when missing, PASV only, the JPEG in a parallel session; TestFtp runs a whole
  session and stores a `.txt`; recordings start 4 s before the event with
  `preRec` 1 (pre-record).
- README checked against the code and brought up to date (status, Docker
  ports, cam2 on the LAN and its library, secrets, CI), with screenshots of
  the Live and Simulator pages. The Live page no longer says the video library
  is still to come.

## v2026.09.26.4 – v2026.09.27.1

- ONVIF (Plan 5): device service (`GetDeviceInformation`, `GetCapabilities`,
  `GetServices`) and PullPoint events on `CAMSIM_ONVIF_PORT` (8000), as
  captured from the camera: WS-UsernameToken sign-in, `Initialized` state on
  subscribe, `Changed` on simulated detections (motion, person, vehicle, pet).
  The capture is in `reference/rlc-1224a/onvif` (sign-in digests redacted).

- Video library (Plan 2): `CAMSIM_LIBRARY_DIR` videos are prepared after
  start (any video converted to the camera's formats; a captured `main.mp4` +
  `sub.mp4` pair copied) and cached; `CAMSIM_VIDEO`, `PUT /sim/api/video` or
  the Simulator page's picker selects one. Live FLV switches at once, RTSP
  within a second, snapshots and new recordings follow; a recording keeps the
  video it was made from. `GET /sim/api/videos`, `/videos/{id}/poster`,
  `reset {video}`, SSE `video`, `state.video`, and `CAMSIM_MAIN_SIZE`.

- RTSP (Plan 5): `h264Preview_01_main` / `_sub` on `CAMSIM_RTSP_PORT` (8554)
  through MediaMTX (in the image), signed in with the camera users; refused
  when RTSP is off, the camera is offline or off, or under `rtsp.refuse`.

- FTP upload (Plan 6): each finished recording goes to an FTP or FTPS server
  as `<remoteDir>/YYYY/MM/DD/<Name>_00_YYYYMMDDHHMMSS.mp4` plus a `.jpg`, like
  the camera; `TestFtp` answers as measured on the real camera (`-56` for a
  partial object, `-454` when it can't connect); faults `ftp.fail` and
  `ftp.delayMs`; `CAMSIM_FTP_*` sets it up at start.

- Web UI (Plan 3, `CAMSIM_WEB_UI=true`): token sign-in with a session cookie;
  Live (sub and main, snapshot, event triggers), Playback (calendar,
  recordings, playback, downloads), Settings (whole-object writes with the
  camera's validation) and Simulator (power, events, faults, actions, reset,
  counters, live log). The control API gains the routes it uses (media,
  recordings, settings, users) and accepts the session cookie, with the
  `X-CamSim-UI` header required for writes.
- `scripts/cam-ui.sh`: finds a camera in local Docker or the cluster and opens
  its UI.
- The captured RLC-1224A reference replies are in the repository.

- cam2 runs in the cluster (Plan 4): `cam2.skylar.technology` with a Let's
  Encrypt certificate pushed daily like cam1's, and cams shows it next to Den.
  The release workflow now deploys it (pinned by digest in kube-setup) before
  tagging.
- `scripts/sync-secrets.sh`: syncs `KUBE_SETUP_DEPLOY_TOKEN` (GitHub refuses
  `GITHUB_*` names), creates `cam2-camera-credentials`, and has `--gh-login`.

## v2026.09.26.3

- Control API actions `power-off` and `power-on`: the camera goes dark
  (connections drop, sessions end, the recording in progress closes, events
  are refused) until power-on boots it like a reboot. `state.power` reports
  `on`, `off` or `booting`.
- README: API reference for the simulated camera API and the control API.

## v2026.09.26.2

- Fixture clips are 12 s (players skip 10 s), built with fast presets under a
  cross-process lock; `ensureFixtures` and `defaultFixtureDir` are exported so
  test runners can build them once in a global setup.

## v2026.09.26.1

First release: the headless core (Plan 1).

- A simulated Reolink RLC-1224A (firmware v3.2.0.6011_2607012059) on HTTP and
  HTTPS: login and sessions, device info, settings with the firmware's
  whole-object write semantics, Search, Download, Snap and FLV live (H.264 sub,
  H.265 main with the legacy codec id 12), certificates, Reboot.
- The firmware's quirks are always on: the four token-rejection shapes, one
  Search and one Download at a time, raw Download source, text/html JSON
  replies, partial writes that reset omitted keys after a reboot.
- Faults to switch on: refused, dropped or slow downloads, FLV resets, failing
  or ignored settings, offline, latency, Snap errors; one-shot token revoke,
  reboot and connection drops.
- Control API (bearer token, SSE, openapi.yaml): events that create
  recordings, seeded recordings, faults, actions, reset, request log, state.
- Fixture media from ffmpeg test patterns; no camera footage anywhere.
- Container image (amd64, arm64), compose file for three cameras, in-process
  `createCamSim()` for tests, secrets sync script.
- cams' unit and e2e suites pass against cam-sim (checked in CI).

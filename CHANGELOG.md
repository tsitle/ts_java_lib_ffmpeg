# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

## [1.2.6] - 2026-11-28 UNRELEASED

### Changed

- updated 'ts_lib_xrtxp' version to 1.2.5
	- TsLibXrtxp: fixed handling of 'Cumulative number of packets lost' value in RTCP Receiver Report (RR) blocks

## [1.2.5] - 2026-11-25

### Changed

- updated 'ts_lib_xrtxp' version to 1.2.4
	- TsLibXrtxp: added support for RTP media direction (read-/send-only) in SDP consumer

- improved GraalVM JDK installation in Docker Images

### Fixed

- transcoding video with a hardware accelerated decoder could fail because of incorrect initialization of the pixel format

## [1.2.4] - 2026-11-21

### Added

- support for disabling audio/video decoders

### Changed

- improved support for RKMPP hardware accelerated video de-/encoders (for Rockchip CPUs)

### Fixed

- allow MPEG2-video without decoder 'extradata'

## [1.2.3] - 2026-11-03

### Added

- FfmpegHelperFfLibVersion class for retrieving the FFmpeg version directly from the FFmpeg shared library
- support for more RKMPP hardware accelerated video encoders (for Rockchip CPUs) 
- more Unit Tests

### Fixed

- fix settings for MJPEG video encoder when not using RTP-compatible output mode

## [1.2.2] - 2026-11-01

First release after taking this library out of the [Java RTSP Server](https://github.com/tsitle/ts_rtsp_server/) project.

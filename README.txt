ARES-SDRplay v1.0.2 (beta) by N2MDX - receive-only SDR program for SDRplay RSP radios

Requirements: Windows 10 or 11 with Microsoft .NET Framework 4.x (already on every up-to-date PC),
an SDRplay RSP radio, and SDRplay's free API (driver).

FIRST TIME
 1. Install the SDRplay API from https://www.sdrplay.com/api/ (version 3.15 or later is best).
    If you already use SDRuno or another SDRplay program, the API may be installed already.
 2. Unzip this package to a normal folder, for example C:\ARES-SDRplay.
 3. Run SETUP.bat, then RUN.bat.
 4. Plug in the RSP radio and close other SDR programs. Click CONNECT.
 5. Choose the radio and the antenna, then click the green CONNECT button.

AFTER THAT
 Plug in the radio and press PWR.

RADIOS
 RSP1A, RSP1B, RSP2, RSP2pro, RSPduo (one tuner at a time), RSPdx, RSPdx-R2 and the original RSP1.
 The networked nRSP-ST is not supported in this version.

GAIN
 Leave AUTO GAIN on. If OVERLOAD shows, move RSP RF GAIN down, or turn on the broadcast notch
 in the CONNECT window.

RECORDING
 Click RECORD to open the ARES RECORDER window, then press its red RECORD button.
 Files go to Documents\ARES Recordings unless you choose another folder.

IF SOMETHING GOES WRONG
 "Service is not answering": click CONNECT, then RESTART SERVICE, wait a few seconds, then REFRESH.
 For help, click CONNECT, then COPY LOG, and paste the text into your message to miken2mdx@gmail.com.

NOTICE
 ARES-SDRplay is an independent program. It is not made or endorsed by SDRplay Limited.
 SDRplay and RSP are trademarks of SDRplay Limited. The SDRplay API is not part of this package.

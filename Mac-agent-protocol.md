# Mac agent protocol

`airvita-agent` runs on the Mac (LaunchAgent `com.airvita.agent`). AirVita talks to it with one text command per line:

```
  TCP 47800 : one text command per line
      HELLO 1 <token> <vita name>  -> OK <mac name> | DENIED
      LIST                         -> APP <0|1> <name> ... END
      OPEN <name>                  -> OK | ERR <reason>
      QUIT <name>                  -> OK | ERR <reason>
      SHOW <name>                  -> OK <detail> | ERR <reason>
          (window moved to the Vita screen and put in full screen)
      RUNNING                      -> RUN <pid> <name> ... END   (open applications)
      SHOWPID <pid> / QUITPID <pid>-> OK <detail> | ERR <reason>
      ICON <name> / ICONPID <pid>  -> PNG <bytes>, then <bytes> of PNG | ERR <reason>
      SUNPIN <4 digits> <name>     -> OK | ERR <reason>
          (the Vita's built-in Moonlight client is pairing: type its PIN into
           Sunshine through its web API, login in sunshine.netrc)
          (48x48 application icon, for the Vita list)
      MIRROR <0|1>                 -> OK <detail> | ERR <reason>
          (start / stop AirPlay screen mirroring to this Vita)
      AIRPLAYS                     -> DEV <on 0|1> <name> ..., END   (AirPlay screens seen by the Mac)
      TARGET                       -> TARGET <name>   (screen the applications go to: the Vita
                                      or the AirPlay screen the mirroring was moved to)
      AIRPLAY <name>               -> OK <detail> | ERR <reason>
          (mirror to that AirPlay screen instead of this Vita; its own name = back to the Vita).
          While mirroring goes to another screen, SHOW / SHOWPID move the
          applications to that screen (airplay_target.txt).
      SCREENS                      -> SCREEN <id> <main> <w> <h> <name> ...
                                      VITA <id|0> <mirrored screen|0>, CUR <choice>, END
      SCREEN <main|ext|id|auto>    -> OK <detail> | ERR <reason>
          (Mac screen copied on the Vita, or ext = separate display; kept in
           screen.txt and applied again after each MIRROR 1; auto = let macOS choose)
      LANG <fr|en>                 -> OK   (language of the answers, French by default)
      PING                         -> PONG
      BYE
  UDP 47801 : discovery, "AIRVITA? 1" -> "AIRVITA! 1 47800 <mac name>"

```

Files in `~/Library/Application Support/AirVita/`: `apps.txt` (allowed apps), `tokens.txt` (approved Vitas), `screen.txt` (mirrored Mac screen), `airplay_target.txt` (other AirPlay screen), `lang.txt` (language of the Mac windows), `sunshine.netrc` (Sunshine login, 0600), `icons/`.

Helpers run in fresh processes (`--show`, `--showpid`, `--quitpid`, `--running`, `--mirror`, `--airplay-list`, `--screens`, `--screen`, `--displays`, `--icon`) so that window and display lists are always current.

Wi-Fi adapter protocol (Vita ↔ ESP32-S3): discovery `AVPAD? 1` on UDP 47821 → `AVPAD! 1 <port> <name>`; 36-byte input packets `AVP1` on UDP 47820; status `AVPAD+ 1 usb=<0|1> paired=<0|1>`.

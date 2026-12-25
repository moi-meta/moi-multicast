# moi-multicast

Optional Android Wi-Fi multicast lease for moi-network or other receivers. Install `moi-multicast@0.1.0` only in Android builds that receive group traffic. Supports ARM64 and x86-64 on moi 2.3.x and later 2.x. This separate package keeps ACCESS_WIFI_STATE and CHANGE_WIFI_MULTICAST_STATE out of unicast apps.

```scheme
(import
  moi-multicast:multicast
  moi/ui)

(defview lobby [searching?]
  (multicast/listen :lan searching? (ui/text "Local devices")))
```

Use a unique key for each live session. Set the flag false as soon as the session times out, is cancelled or no longer needs multicast. The lease releases on pause and disposal and reacquires on resume. Handle the native-service events held, released and unavailable. Wi-Fi filtering may still require manual join. See the [release probe](tests/probe/main.moi).

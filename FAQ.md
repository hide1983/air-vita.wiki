# FAQ

**Does AirPlay work over the Internet?**
No: the Mac connects to the Vita and finds it with Bonjour on the local network. Away from home, use [Remote play](Remote-play) (Sunshine + Moonlight).

**Why an ESP32-S3 adapter?**
macOS has no way for an app to create a virtual controller without a restricted Apple entitlement, and Sunshine cannot create one on macOS. The adapter is a real USB controller for the Mac, and it frees the Vita's Bluetooth (which shares its chip with the Wi-Fi).

**Does the Bluetooth controller work on 3.65–3.74?**
No, the kernel plugin only has offsets for 3.60 (it stays inactive elsewhere). Use the Wi-Fi adapter.

**Can I use the Vita as a second screen?**
Yes: MAC SCREEN > SEPARATE DISPLAY.

**How do I change the language?**
On the Vita, the FR | EN button at the top of the menu. In the installer, the picker at the bottom left (it also sets the Vita and the agent).

**Is it safe?**
The agent only opens or quits the apps you chose, and only for a Vita you approved on the Mac. Do not open port 47800 on your router.

**How can I support the project?**
☕ <https://buymeacoffee.com/hide1983>

# My Meds Live

The viewer page for the My Meds live link. It holds no data: the secret code after "#" in the link names a private ntfy.sh topic, and the page reads updates from there. The key after "." in the link decrypts them (AES-256-GCM): ntfy.sh only stores ciphertext, and the page ignores anything not sealed with that key. What is shown (medicine names, reasons, meals, water, history, health log) depends on the switches in the app; dose times and counts always show.

The page has an EN | ES switch in the top bar. It starts in the language of the phone and remembers the choice on that phone. The page words are written in both languages as `L(English, Spanish)`. Spanish for medicine names, notes and menus comes from the app inside the encrypted plan (`es`, a list of English to Spanish) and must never be written in this repository. Anything without a translation, and the health page, is shown as the app sends it.

# Subnet Pizza

A visual way to learn subnetting: the 256 addresses of 192.168.1.0/24 go around one pizza, and every bit students borrow cuts every slice in half.

**[▶ Play it live](https://richardtokar.github.io/subnet-pizza/)** · No install, no login — runs in any modern browser.

![Screenshot of Subnet Pizza](.github/screenshot.png)

## What students do

- **Learn mode:** pick a prefix from /24 to /30 (or flip the mask bits worth 128, 64, 32, and so on) and watch the pizza re-cut. The page shows the subnet mask, slice size (256 − mask), number of slices, usable hosts per slice, and where each slice starts.
- Type the last number of a 192.168.1.x address, press **Random**, or tap a slice. The page shows which slice the address lands in, the math behind it (for example, `77 ÷ 32 = 2.41 → round down to 2 → 2 × 32 = 64`), and the network, first usable, last usable, and broadcast addresses.
- Get a "Router lab" tip for each answer: the LAN IP and mask to set and a matching DHCP pool range.
- **Challenge mode:** enter a name, then work through 4 rounds at /24, /25, /26, and /27. Each round gives a random host address, and students fill in the network, first usable, last usable, and broadcast addresses.
- Wrong boxes stay red until fixed, and hints get more specific after each wrong check. The pizza adds slice labels after the first miss.
- Finish all four rounds to get a **completion code** (format `PZ-XXXXXX`) tied to the student's name, with a copy button and a count of wrong checks along the way.

## Learning objectives

- Students will be able to convert between a CIDR prefix (/24–/30) and its subnet mask.
- Students will be able to calculate block size, number of subnets, and usable hosts per subnet.
- Students will be able to find the network, first usable, last usable, and broadcast addresses for any host in 192.168.1.0/24.
- Students will be able to explain how borrowing one more bit doubles the number of subnets and halves their size.
- Students will be able to plan a router LAN address and DHCP pool that fit inside one subnet.

## Exam alignment

- **CompTIA Network+ (N10-009):** 1.0 Networking Concepts
- **CompTIA A+ Core 1 (220-1201):** 2.0 Networking

## Using it in class

- **Time:** 10–15 minutes in Learn mode to introduce the idea, then about 10 minutes for the Challenge.
- **Mini-lesson:** project Learn mode and click through /24 → /25 → /26 → /27 so the class sees each cut double the slices. Ask students to predict the next slice size before you click.
- **Exit ticket or assignment:** have students finish the Challenge and turn in their name and completion code (for example, through a Google Form or your LMS).
- **Checking completion codes:** open the page with `#teacher` at the end of the URL (`https://richardtokar.github.io/subnet-pizza/#teacher`). Paste one student per line, name then code, separated by a comma or tab (a spreadsheet export works). The checker marks each line as a match or not and shows the expected code.
- **Each new term:** codes are built from the student's name plus a `CLASS_KEY` value near the top of the script in `index.html`. If you host your own copy, change `CLASS_KEY` each term so old codes stop matching. Anyone who reads the page source could work out a code, so treat it as a completion check, not a secure test.

## Run it locally

```bash
git clone https://github.com/richardtokar/subnet-pizza.git
cd subnet-pizza
# then open index.html in any modern browser
```

The page loads its fonts from Google Fonts. Without an internet connection it still works and falls back to system fonts.

## License

Released under the [MIT License](LICENSE). © 2026 Richard Tokar. Teachers: feel free to use and adapt it with your classes.

## About

Built by [Richard Tokar](https://richardtokar.us), Computer Technology teacher at OCM BOCES.

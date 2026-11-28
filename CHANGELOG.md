# Changelog

Newest first. The site goes live when `main` is pushed (GitHub Pages).

## 2026-11-21 to 2026-11-29: Voocado section, Smols-first branding

What changed, and why:
- **Voocado section** (`#voocado`, support block at `#support`). Voocado is the publisher name on the Unity Asset
  Store, and Unity needs a working publisher website and support contact. The section is first after the hero and is
  linked from the listings for support. It has:
  - the brand header (mark, Outfit wordmark, "Curated game assets")
  - five pack cards, all "In review · coming soon" with no store links yet: Glasshouse Garden Shop, Sugarloaf Lane
    Bakery, Tapioca Terrace Bubble Tea Cafe, Buttermilk Corner Convenience Store, Peppermint Pier Ice Cream Shop
  - a "How our packs are made" line (AI-assisted: Claude writes the Blender build scripts; we direct and review)
  - the support email.
- **Smols-first branding.** The owner wants the studio presented as the Smols, with Minivoc as a side character. All
  Minivoc mentions are gone from the text, alt text, meta tags and the 404 page. The hero and some pictures still show
  the big avocado.
- **Our games** shows only **Idle Voc Tycoon** (codename, in development).
- **Shelved, not deleted:** The Smols cast, the Art styles section and the three earlier game cards are hidden with
  the `hidden` attribute. A `[hidden] { display: none !important; }` rule makes sure they stay hidden.
- **Removed:** the placeholder Unity asset cards and the generic Asset Store links.

Checks: every push was checked on the live site. The page and the pack covers return 200 over https, there are no
anchor links to hidden or missing sections, and there are no Asset Store links. There is no automated test or build
step.

Next: when Unity approves a pack, swap its "In review" badge for a "View on Asset Store" button. The garden shop and
bubble tea store URLs are known; the bakery URL has to come from the Publisher Portal. Optionally, swap the hero and
game pictures for Smol-led ones.

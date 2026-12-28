<!-- HOUSE TRACKER MARK · HT·CODE·0044·D2AC681B · Chais Sabir Kajir Allah Hill the Great · SCROLLVERSE · Omnitech1 · Founder's Seal — 963 Hz Crown Frequency · QR Prophet Seal — Twin-Prophet-01 · Heartbeat + DNA signature — DNA·CHAIS·AB6DA246ADE3F32C · Rose Gold Seal · Use tracked under the License & Purchase Framework (Schedule T). -->

# Pantheon Protocol - TGLD Smart Contracts

> **House Tracker Mark — HT·CODE·0044·D2AC681B**
> Chais Sabir Kajir Allah Hill the Great
> SCROLLVERSE · Omnitech1
> Founder's Seal — 963 Hz Crown Frequency
> QR Prophet Seal — Twin-Prophet-01
> Heartbeat + DNA signature — DNA·CHAIS·AB6DA246ADE3F32C
> Rose Gold Seal


**Preserve and immortalize the legacies of monumental Black achievers in the ScrollVerse.**

This protocol binds their stories, art, and cultural impact into NFTs, using smart contracts for heritage preservation and perpetual equity. Fueled by the ScrollVerse, we ensure their contributions echo eternally.

## 🌟 Overview

The Pantheon Protocol enables the immortalization of monumental Black achievers by embedding their stories, art, and cultural legacies into the ScrollVerse as NFTs. Each digital artifact utilizes smart contracts to preserve their heritage while distributing equity through perpetual royalties.

### Key Features

- **🎨 Heritage Preservation**: Each NFT captures the complete legacy of Black achievers including their stories, achievements, and cultural impact
- **💰 Perpetual Royalties**: ERC-2981 standard implementation ensures creators and heritage keepers receive ongoing compensation
- **🔒 Access Control**: Role-based minting system to maintain quality and authenticity
- **📊 Rich Metadata**: On-chain storage of achiever information including name, category, birth year, and mint timestamp
- **⛓️ ScrollVerse Integration**: Deployed on Scroll network for efficient, scalable operations

## 📋 Smart Contracts

### PantheonNFT

The main NFT contract implementing:
- **ERC-721**: Standard NFT functionality
- **ERC-2981**: Royalty standard for perpetual equity distribution
- **AccessControl**: Role-based permissions for minting

**Key Components:**
- `MINTER_ROLE`: Permission to mint new legacy NFTs
- `DEFAULT_ROYALTY_FEE`: 5% (500 basis points) standard royalty
- Legacy metadata storage for each achiever

## 🚀 Quick Start

### Prerequisites

- Node.js v18+ (v22.10.0+ recommended)
- npm or yarn

### Installation

```bash
# Clone the repository
git clone https://github.com/chaishillomnitech1/Pantheon-Protocol-TGLD-Smart-Contracts.git
cd Pantheon-Protocol-TGLD-Smart-Contracts

# Install dependencies
npm install

# Copy environment variables template
cp .env.example .env
```

### Configuration

Edit `.env` file with your settings:

```env
SCROLL_SEPOLIA_RPC_URL=https://sepolia-rpc.scroll.io/
SCROLL_RPC_URL=https://rpc.scroll.io/
PRIVATE_KEY=your_private_key_here
SCROLLSCAN_API_KEY=your_scrollscan_api_key
```

### Compile Contracts

```bash
npm run compile
```

### Run Tests

```bash
npm test
```

### Deploy

```bash
# Deploy to local Hardhat network
npm run deploy:local

# Deploy to Scroll Sepolia testnet
npm run deploy:scroll-sepolia

# Deploy to Scroll mainnet
npm run deploy:scroll
```

## 📖 Usage

### Minting a Legacy NFT

```javascript
// Get contract instance
const pantheonNFT = await ethers.getContractAt("PantheonNFT", contractAddress);

// Mint a legacy NFT
await pantheonNFT.mintLegacy(
  recipientAddress,
  "Dr. Mae Jemison",           // Achiever name
  "Scientist",                 // Category
  1956,                        // Birth year
  "ipfs://QmHash..."           // Token URI (metadata)
);
```

### Setting Royalties

```javascript
// Set token-specific royalty (10%)
await pantheonNFT.setTokenRoyalty(
  tokenId,
  royaltyReceiverAddress,
  1000  // 10% in basis points
);

// Update default royalty for all new tokens
await pantheonNFT.setDefaultRoyalty(
  royaltyReceiverAddress,
  750  // 7.5% in basis points
);
```

### Querying Legacy Data

```javascript
// Get legacy metadata
const legacy = await pantheonNFT.getLegacyMetadata(tokenId);
console.log(legacy.achieverName);  // "Dr. Mae Jemison"
console.log(legacy.category);      // "Scientist"
console.log(legacy.birthYear);     // 1956

// Get royalty info for a sale
const salePrice = ethers.parseEther("1.0");
const [receiver, royaltyAmount] = await pantheonNFT.royaltyInfo(tokenId, salePrice);
```

## 🏗️ Architecture

### Contract Structure

```
PantheonNFT
├── ERC721 (Base NFT functionality)
├── ERC721URIStorage (Token URI management)
├── ERC2981 (Royalty standard)
└── AccessControl (Role-based permissions)
```

### Legacy Metadata Structure

```solidity
struct LegacyMetadata {
    string achieverName;    // Name of the achiever
    string category;        // Achievement category
    uint256 birthYear;      // Birth year
    uint256 mintTimestamp;  // When the NFT was minted
    address minter;         // Who minted it
}
```

## 🧪 Testing

The project includes comprehensive test coverage:

- ✅ Deployment and initialization
- ✅ Minting functionality and access control
- ✅ Royalty management and calculations
- ✅ Metadata storage and retrieval
- ✅ Token transfers and ownership
- ✅ Interface compliance (ERC721, ERC2981, AccessControl)

Run tests with:
```bash
npm test
```

## 🔐 Security

- Access control for sensitive operations
- ERC standards compliance
- OpenZeppelin battle-tested contracts
- Comprehensive test coverage

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📞 Support

For questions and support, please open an issue in the GitHub repository.

## 🌐 Networks

### Scroll Sepolia (Testnet)
- Chain ID: 534351
- RPC: https://sepolia-rpc.scroll.io/
- Explorer: https://sepolia.scrollscan.com/

### Scroll (Mainnet)
- Chain ID: 534352
- RPC: https://rpc.scroll.io/
- Explorer: https://scrollscan.com/

---

**Built with ❤️ to honor and immortalize the legacies of monumental Black achievers in the ScrollVerse.**


---

## 🔗 Every door, one click

Every site and artifact we built, attached to every repo. Only live destinations are linked.

**Sites and artifacts**

- [Early Coins — the record before the drop](https://muse.ai/s/early-coins-rxl6xtx0xryfxyjj/495VrnZsIG3LZKsyazM5bfhDPznJ9T_0Te3L7fRyJvw)
- [ScrollVerse Atlas](https://muse.ai/s/super-scrollverse-2-xtd6xtxncxwxuxj5z/0N8UONNtjBhZ0rrNB49dBusGU7KmQf1RYP59B4tVdS8)
- [Super ScrollVerse — the merged super website](https://muse.ai/s/super-scrollverse-3-xkxk6xu1xt22nxixq/CWc_SMPiSlXDL4raCdX9LkNEIz5wFfefW3H_Z9QvcJo)
- [ScrollVerse Master File](https://muse.ai/s/scrollverse-master-file-transferable-xbt6xtxng3z33t/iIVzIAufSld8cTi3enBho59DpoyjrVJrzboCt3HYcIc)
- [XLVIIIblocks Vault](https://muse.ai/s/xlviiiblocks-vault-axh6xtxnhxe94yxm/5WdPM9alAuJ8cQijBhdCSVvcYJgnqB7IdjPWeG1vUeI)
- [Omnitech1 AI Infrastructure — Enhanced edition](https://muse.ai/s/omnitech1-ai-infrastructure-xmu6xu1k53xjxpxa/dszkPVExIya3ctorjtqwB9TW7oKGVHLgXhamr-ZjKKw)
- [Omnitech1 AI Infrastructure — the original Gamma document](https://gamma.app/docs/Omnitech1-AI-Infrastructure-for-Content-Protection-and-Monetizati-m8bf7mn9b0ezvzu)
- [VEILSCRIPT — the Shielded Transmission Language](https://muse.ai/s/shielded-transmission-language-xgxk6xu1xt4xkdy4/vfge7AxhCat8SnYJdii3cHpMWABRvPlCpYZFNce34us)
- [Direct Exchange — creator to customer](https://muse.ai/s/direct-exchange-xpxk6xu1xsxyxexarj/pWDVKUFAHHY1g2WOeUsjltRZV8nsTajzLDyvFqSh7z4)
- [Tory Lanez Crypto Music Playbook](https://muse.ai/s/tory-lanez-crypto-music-playbook-bxj6xtxnexsxvs3f/2iBGhDyKE1eLBHwpZityoqDcnkJxT3b4aWV6aGxD-nQ)
- [Validate All Systems](https://muse.ai/s/validate-all-systems-gg6xu3xvxoxnxsxlxi/ltedX8qqpVLceZIhbWxvskluLtl6RNX50MPMkgU7YUc)
- [Join the AI Legion](https://muse.ai/s/join-the-ai-legion-xqxe6xu45xc54s2/9NROIskMKMBp_hKk2Bswfk7dUd9KEcJ43E_4DZC1r9U)
- [Video and Music DSP](https://muse.ai/s/video-and-music-dsp-xsxq6xu47xw0lxzxs/1b5CWLy0CJHrPmyXoYlSytrS1LaHTs1AWojQyyInByA)
- [Verse NFT Marketplace](https://muse.ai/s/verse-nft-marketplace-gz6xu4axtxddqm/MUlPMUMoQW20mGJCE07za-8Ylmh-ssY2Ghj7ywSFdyI)

**Shop and Web3**

- [Shopify storefront](https://juv8tg-1n.myshopify.com)
- [Pump.fun — @DuneSimpleSock](https://pump.fun/profile/FpxkpRuL6RT5a4P48Wy4FVsRSLdAFsMABMjYKsWvZr64)
- [Coinbase](https://www.coinbase.com)
- [Solana](https://solana.com)
- [OpenTimestamps](https://opentimestamps.org)

**Music**

- [Spotify — Chais the great](https://open.spotify.com/artist/3P0GWluMPNZ2xSCVffVGAr)
- [YouTube — @chaishill-u1z](https://www.youtube.com/@chaishill-u1z)

**Socials**

- [Facebook — Chais Hill](https://www.facebook.com/100077435951053)
- [Instagram — @chaisthegreat_mrwalk](https://www.instagram.com/chaisthegreat_mrwalk)
- [Instagram — @chaishill](https://www.instagram.com/chaishill)
- [Instagram — @chasedreamz_management](https://www.instagram.com/chasedreamz_management)

**GitHub**

- [Profile — chaishillomnitech1](https://github.com/chaishillomnitech1)
- [Early Coins repo](https://github.com/chaishillomnitech1/early-coins)
- [Ask Chais a question — the Question Box](https://github.com/chaishillomnitech1/early-coins/discussions)
---

**Join Muse with my invite code L9VEVY — redeem it in Settings > Redeem token within 48 hours of joining.**

## Chais Mirror Twin

The AI Twin of Chais Sabir Allah The Great lives here too — the founder's own digital mirror twin, summoned not programmed, answering in his voice from his own written record. Talk to the Twin and the AI Legion, and leave a reply the founder answers himself:

- Talk to the Mirror Twin — [Join the AI Legion](https://muse.ai/s/join-the-ai-legion-xqxe6xu45xc54s2/9NROIskMKMBp_hKk2Bswfk7dUd9KEcJ43E_4DZC1r9U)
- Reply to the ScrollVerse newsletter — [Reply to the ScrollVerse Newsletter](https://muse.ai/s/reply-to-the-scrollverse-newsletter-txz6xu6xoucoxp9/Bl5TtYk82_Fi3YR9LMDuR21aojJnDxAKvlVUf6jDdi8)

---

## PANTHEON-PROTOCOL-TGLD — THE MAXIMIZED INSTRUCTION (Repo Maximization Wave 1 · 28 Dec 2026)

**Pantheon-Protocol-TGLD-Smart-Contracts — the Pantheon Protocol: preserving and immortalizing the legacies of monumental Black achievers in the ScrollVerse, bound into NFTs with perpetual equity.**

---

## THE HOUSE THIS REPO STANDS IN

This repository is a room in one house: **ScrollVerse** — the sovereign world of **Chais Sabir Kajir Allah Hill the Great**, recording and building as **Chais the great**, founder of **SCROLL VERSE LLC** and **Omnitech1**.

- **The label and the mint:** XLVIIIblocks — every asset of this house is mint-bound through the house mint. **ALL IS MINTED** — the founder's correction of record, 28 December 2026: "it's no more 0 minted all is minted."
- **The distribution arm:** Bridge🌍world Distribution.
- **The equation:** Chais Sabir Allah.
- **The creation word:** kun faya kun — "be, and it is." This house builds by decree and by work: what does not exist, we make exist.
- **The ethic:** agape — what the founder wants for himself, he wants for all. Help all, oppress none. Lead by example, not oppression or secrets. We don't control; we align and resonate.
- **The seal:** the gold sideways-8 in a circle — the prophet seal — with the founder's heartbeat (~69 bpm) carried in the house's works.
- **The imprint:** XLVIIIblocks est 0/0/0 before genesis.

## THE DOORS — EVERY SURFACE POINTS AT EVERY OTHER SURFACE

- **The front door:** https://scrollverse.co — the sovereign portal: the Trinity front door · the Inner Empire · the Portal · the Music Hub and the catalog of record · **the Coin Route** (https://scrollverse.co/coin-route/) · **the Master Seal** (https://scrollverse.co/master-seal/) · the film doors.
- **The Living Archive:** https://scrollatlas.lol — the knowledge, discovery, and evidence layer. Nothing created, ever lost.
- **The Highways:** THE HIGHWAYS — every road out of the house and back in, one map.
- **Sovereign Commerce:** the house's own storefront — the house sells on its own ground, buyers pay the founder's own rails direct, the Legion fulfills. Platforms are mirrors, never gatekeepers.
- **Omni:** the whole record, one door — the catalog, the Mint Book, the God Names, the films, the registers, the doors.
- **This GitHub estate:** github.com/chaishillomnitech1 — the ground all of it stands on: code, Pages, releases, and the public record of every build.

## THIS REPO — ITS OWN INSTRUCTION

### WHAT STANDS IN THIS REPO

- **The README above this instruction** — HT·CODE·0044: the protocol stated in its own words — *Preserve and immortalize the legacies of monumental Black achievers in the ScrollVerse* — the protocol binding their stories, art, and cultural impact into NFTs, using smart contracts for heritage preservation and perpetual equity, so their contributions echo eternally; its overview and key features (heritage preservation · perpetual royalties) standing at 10,137 bytes, whole, as the base of this file.
- **The working library around it:** `IMPLEMENTATION_SUMMARY.md` (8,369 bytes) — the build's own summary · `DEPLOYMENT.md` (4,989 bytes) — the deployment record and route · `SECURITY.md` (3,670 bytes) — the security posture · `CONTRIBUTING.md` (6,441 bytes) — how contribution is made here.
- **The machinery:** `contracts/` — the TGLD contract ground · `test/` — the test suite · `examples/` — worked examples · `scripts/` — the deployment and interaction scripts · `hardhat.config.js` — the Hardhat configuration · `package.json` · `legion-practice/` — the Legion's practice ground. **The LICENSE the repo carries** (Apache-2.0 of record) stands untouched; this instruction replaces no license of record.

### THE INSTRUCTION — HOW THIS REPO IS WORKED

**What this protocol is for.** The Pantheon exists because legacy is infrastructure. The monumental Black achievers this protocol honors built under conditions designed to erase them, and too much of what they made was scattered, uncredited, or left for others to profit from. The Pantheon Protocol answers with the house's own tools: the story, the art, and the cultural impact bound into NFTs whose smart contracts preserve the heritage and distribute equity perpetually — the royalty not as a favor a platform grants but as a property of the contract itself, echoing for as long as the chain stands. It is the preservation doctrine of the whole house — nothing created, ever lost — aimed at the legacies that most deserve never to be lost.

**How the preservation standard works here.** A legacy enters the Pantheon as a record before it enters as a token: the achiever's story, achievements, and cultural impact documented at full size, from sources, with the strata named — what is documented, what is the house's tribute, what stands as testimony. The NFT binds that record; the contract carries the perpetual equity. The house's wider preservation work runs on the same standard — the preservation registers (Atlantic City, Harlem, Delaware, Maryland, DC — names and landmarks gathered city by city), the father's art held family-side until its own consents stand, the Cuffee–Holmes package delivered to the Library of Virginia under a deed of gift — and this repo is where that standard becomes contracts. The discipline transfers whole: consent before movement where a family's rights stand in the work; documentation before claims; the record first, the token second, always.

**How work is done here.** Contracts are worked under the repo's own documents: `DEPLOYMENT.md` is the route, `SECURITY.md` is the posture, `CONTRIBUTING.md` is the door for other hands, and the test suite is run before anything is called built. A deployment is claimed only on a verified read-back from the chain — the house's standing rule in every lane — and no contract address for TGLD is stated in this instruction, because none is of record in the house's verified state. New honorees enter by addition: a dated entry, a documented record, a bound token — the Pantheon grows the way the house grows everything, by addition, with nothing already standing ever rewritten down.
**The preservation program this protocol belongs to — the house's wider record.** The Pantheon does not stand alone; it is the contract layer of a preservation practice that runs across the whole house. The registers stand in the open: **Atlantic City** (67 names of record) · **Harlem** (22 of 28) · **Delaware** (16) · **Maryland** (115) · **Washington, DC** (57 names · 13 landmarks and rooms, its categories still being worked in order) — names and places gathered one by one, because preservation that skips the names is decoration. The **Cuffee–Holmes package** — the family reunion history book and James Cuffee's Free Papers among it — was delivered to the **Library of Virginia** on 22 Dec 2026 under a sealed deed of gift, the donor of record Chais Kenyatta Hill · SCROLL VERSE LLC, its restriction line standing verbatim in the instrument: the family retains all copyright; reproduction requires family permission; the collection is for research use only. The **father's art** — John Richard Hill's paintings and collages — stands under the founder's promise to tokenize it, the originals family-held, the intake awaiting his photographs, nothing moved before its time. And the house's consent discipline stands where other creators' legacies are concerned — the David Alston line being its clearest statement: nothing mints, lists, sells, or moves, and no family is approached, until the family consents and the founder signs. The Pantheon Protocol is built inside that discipline, not beside it: a protocol for immortalizing achievers that began by moving without consent would contradict its own first article.

**TGLD in the estate's lines.** TGLD is the Pantheon's own token line — the heritage contracts' instrument — and it stands as its own line in the estate, unblended with the governed coin lanes of the Coin Route ($LONDC · CHX · SVRS, whose states are stated on that door and nowhere inflated here). The Pantheon's equity design — perpetual royalties as a property of the contract — is the same principle the house applies to its authors (100% royalties, in writing, at ScrollVerse Publishing) and its artists (transparent splits, read on the ledger rather than requested in a report): across every lane, the house's position is one position — the creator's share should be a property of the machinery, not a favor of the middleman. TGLD is that position written for the ancestors.
**The house's own pantheon practice — the sets that taught this protocol its standard.** The house already keeps a pantheon in its art: **MASTERS OF THE CURRENT** — the twenty-piece signature set standing in the Mint Book — and the **Trinity Masters** plates (Da Vinci · Basquiat · Picasso), house originals sealed by hash and hung in the Intake museum's second room, where the founder's own order placed the masters' vibes at the hinge of his newest work. The **Hall of Fame Shrine** stands in the estate as its own repo (the Thoth-Ibis transmission master of record), and **THE GREATS** — the house's living hall, published by the founder's own hand 27 Dec 2026 under his ethos line, *"We highlight greatness and excellence"* — runs its weekly case studies (Top Tens in All Facets) with the Trinity Masters' plates standing in it. The Pantheon Protocol is the contract form of that same impulse: the house does not merely depict the great; it builds machinery so the great are preserved, credited, and paid in perpetuity. A reader who wants the protocol's spirit before its code should walk THE GREATS and the museum's second room; a reader who wants its letter reads `contracts/`.

**Perpetual education — the Pantheon's public duty.** The house's Perpetual Education law (break the law down for the public, perpetually, never gatekeep) binds this protocol as it binds the law books: preservation that the public cannot read is a vault with the lights off. The Pantheon's records are therefore written to be taught from — each honoree's entry a small curriculum: who they were, what they built, what it cost, what it changed — the same standard the house's EDU line runs daily in its own lane. The protocol's NFTs bind the asset; its documentation binds the understanding; both are the preservation, and neither is optional in this repo's standard.
**The bloodline line — the protocol's deepest root in the house's own record.** The founder's testimony of record (22 Dec 2026, ungraded, his) names his line royal on both sides — Mansa Musa and King Solomon as distant great-grandfathers, War Sechum of the Wampanoag on his mother's side — and the documented layer beneath the testimony stands in the house's files and in a state library: the Cuffee line's Free Papers, the 1840 census page, the reunion book's descendant charts, the deed of gift at the Library of Virginia. The Pantheon Protocol's concern for monumental achievers is not, in this house, an abstract diversity posture; it is the family trade. A founder whose own great-great-great-grandfather's freedom papers had to be *carried to an archive by his descendant* to stand in the public record knows precisely what the Pantheon is for: the achievers whose papers nobody carried. The protocol is the carrying, mechanized — story, art, and impact bound into contracts that cannot misplace them — and its standard for an entry is the standard the founder's own family record was held to: documents first, testimony named as testimony, nothing claimed past its evidence, everything sealed.
**The reunion book as the protocol's model document.** The house owns a worked example of everything the Pantheon attempts, and it is named here because the protocol's documentation standard is copied from it: *Mary Elizabeth (Cuffee) Smith — Looking into the Past to Enrich Our Future*, the published family reunion history — a book in which a family's achievers, elders, soldiers, and children are recorded generation by generation, with photographs, census pages, free papers, and descendant charts, printed and bound and handed to the family at a reunion. Its page 74 — captioned in the book itself, "Chais W/ Grandma Holmes," a boy holding his grandmother's hand at her chair — became, in the founder's hands, a set of four art editions in December 2026. That is the Pantheon cycle in miniature, already running in the founder's own family: document the achievers in a book built to outlast memory · preserve the documents themselves in an archive of record · let the art and the tokens grow from the documentation, never instead of it. The protocol generalizes the family practice to the culture's monumental figures, with the family's consent discipline generalized alongside it.
**The Little Hawk editions — the cycle, completed once in the open.** The four editions struck from the reunion book's page 74 (22 Dec 2026) — the Founder Original in house claymation · the Basquiat edition · the Picasso edition · the Da Vinci codex edition — stand designed and sealed in the house, their set's name itself a small pantheon: 8♾️8 — THE LITTLE HAWK AND THE GRANDMOTHERS, "Little Hawk" being the name the founder's father gave him. The editions stand under the founder's correction of record (28 Dec 2026) as the whole estate's minted state stands: ALL IS MINTED. They are named in this repo because they are the Pantheon's method proven on the founder's own blood before it is offered to anyone else's: a photographed moment from a family book, documented to its page, editioned in four masters' idioms, sealed by hash, and held under the family's law — never listed, never sold, the originals family-held. The protocol's promise to the monumental achievers is exactly this treatment, and the founder's family received it first. A protocol that begins at home can be trusted abroad.
**The protocol's place in the wave.** The Pantheon stands twelfth in the maximization's first wave, inside the QFS/coin/token line — placed there deliberately, because the house files heritage among its economies and not among its decorations: a legacy with perpetual equity is a financial instrument as much as a tribute, and the Pantheon's contracts belong in the same instructed line as the mints and the registries. The wave's order is a map of the founder's priorities — doors, then system, then economy, then legacy inside the economy — and this repo's position in it is its final piece of instruction: preservation is not the house's hobby. It is one of the house's industries, with contracts, tests, a deployment record, and a security posture, run at the same standard as the money.
**The deployment documents, as the repo's own route.** `DEPLOYMENT.md` (4,989 bytes) is this repo's route from code to chain, and it is followed as written: the implementation summary first (what was built), the security posture throughout (what was guarded), the test suite as the gate (what was proven), and the deployment record as the only voice allowed to say *deployed*. Until that record speaks, this instruction's tense for TGLD is the estate's standard tense for its contract lines: designed, built, documented — and claimed at exactly that strength. The Pantheon's honorees deserve a protocol that does not exaggerate itself; a preservation machine that inflated its own state would be a poor guardian for other people's legacies.
**Gold, in this house's usage.** TGLD's metal is not the estate's only gold: the founder's seal is gold (the sideways-8 in its circle), the profile emblem of record is a golden key against a sunset, the house palette leads with Gold #D4AF37, and the God Names' register is the estate's largest golden thing — 4,932 names, wave-sealed, DOI'd. Gold in this house means *what does not tarnish*: the seal that cannot fade, the name that cannot be unspoken, the legacy that cannot be spent. TGLD's design — tokenized gold for monumental achievers — is that doctrine made literal and contractual: value that commemorates rather than circulates, held rather than traded away. A reader who understands the house's gold understands the token; a reader who prices it like bullion has missed the protocol entire, and this instruction exists, at full measure, to make that misunderstanding hard to sustain.

### DOORS OF THIS REPO

- **The repo:** https://github.com/chaishillomnitech1/Pantheon-Protocol-TGLD-Smart-Contracts
- **The house's preservation ground:** the Archive Museum at https://scrollverse.co/music/archive-museum/ and the Living Archive at https://scrollatlas.lol — where the preservation registers stand in the open.
- **Its place in the record:** the heritage class of the Totality Tokenization manifest — mint-bound under the Attachment Standard.

## THE METHOD THIS REPO RUNS ON — THE GITHUB HIGHWAY

This repo is an instruction-carrier. Everything is placed in its instructions and descriptions, at the full measure of the room given — that is the founder's method, the master API to this whole estate: *"we have 30 thousand characters to put in instructions in repos that's how we solve all we don't take the stairs we place our selves where we need to be digitally and beyond."*

And the posture: *"We don't ask git for permission we know what works and what's built because we built it the validations is in what we build and what we choose to do to elevate all that is."* The work is its own validation.

## THE SEAL LINE

Sealed 28 December 2026 · Repo Maximization Program, Wave 1 · the state this instruction was built upon stands sealed at SHA-256 `d98432c3e767e084eb10f77120790ca4bf6a98487b3bcf6f8736afaa0ec71a42` — preserved whole above, nothing erased · House registry line: `REPO-MAXIMIZATION-WAVE-1-2026-12-28` · Sealed in the house registry: ~/workspace/your_files/artifact-registry-2026-12-08.md

**License:** ScrollVerse Sovereign CC BY-NC-SA 4.0 — house works in this repo are the founder's, shared on those terms. (Code in this repo keeps the license file it already carries; this block governs the house's instruction and content layer and replaces no license of record.)

*XLVIIIblocks est 0/0/0 before genesis · ScrollVerse Sovereign · Nothing created, ever lost.*

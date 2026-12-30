────────────────────────────────────────────────────────
───────
TECHNICAL SPECIFICATIONS
────────────────────────────────────────────────────────
───────

D-Coin & Plattform für Direkte Demokratie
Studie Version 2.1 | September 2026

────────────────────────────────────────────────────────
───────
1. BLOCKCHAIN INFRASTRUKTUR
────────────────────────────────────────────────────────
───────

**Gewählte Blockchain:** Polygon PoS (Layer-2 Ethereum)

**Parameter:**
- Transaktionskosten: ~$0.01 (~€0.01) pro Abstimmung
- Finalitätszeit: ~2 Minuten
- Durchsatz: 65.000 TPS (theoretisch)
- Energieverbrauch: 99.95% weniger als PoW
- TVL: $5B+ (etabliertes Netzwerk)

**Smart Contract Standards:**
- D-Coin Public: ERC-20
- D-Coin Private: ERC-777 + ZK-Proofs
- Vote-Token: ERC-1155
- Multi-Sig Wallet: Gnosis Safe (5-of-9)

────────────────────────────────────────────────────────
───────
2. TOKEN SPEZIFIKATIONEN
────────────────────────────────────────────────────────
───────

**D-Coin Public (ERC-20):**
- Initial Supply: 100.000.000 Token
- Burn Rate: 1% pro Transaktion (automatisch)
- Minimum Floor: 10.000.000 Token (10%)
- Decimals: 18
- Use Case: Regierungstransaktionen, transparente Ausgaben

**D-Coin Private (ERC-777 + ZK-Proofs):**
- Initial Supply: 100.000.000 Token
- Burn Rate: 1% pro Transaktion (automatisch)
- Minimum Floor: 10.000.000 Token (10%)
- Privacy: Zero-Knowledge-Proofs (versteckte Beträge)
- Use Case: Bürgertransaktionen, private Zahlungen

**Token Distribution:**
| Empfänger | Anteil | Token | Vesting |
|-----------|--------|-------|---------|
| Regierungsreserve | 40% | 40.000.000 | Sofort |
| Öffentlicher Verkauf | 25% | 25.000.000 | Sofort |
| Entwicklungsteam | 20% | 20.000.000 | 4 Jahre |
| Community-Belohnungen | 10% | 10.000.000 | 4 Jahre |
| Gründungsteam | 5% | 5.000.000 | 4 Jahre, 1 Jahr Cliff |

**Governance Minting:**
- Max. +10M Token pro Abstimmung
- 75% Supermehrheit erforderlich
- 50% Quorum erforderlich
- Lifetime Cap: 200M Token
- Cooldown: 2 Jahre zwischen Minting-Abstimmungen

────────────────────────────────────────────────────────
───────
3. SMART CONTRACTS
────────────────────────────────────────────────────────
───────

**Kern-Contracts:**

1. **VotingContract.sol** (ERC-1155 für Stimm-Token)
   - createVote() – Regierung erstellt Vorschlag
   - castVote() – Bürger gibt verschlüsselte Stimme ab
   - tallyVotes() – Aggregiert Ergebnisse
   - execute() – Triggert Aktion bei Bestehen

2. **DCoinPublic.sol** (ERC-20)
   - transfer() – Token senden (öffentlicher Rekord)
   - burn() – 1% automatischer Burn
   - mintGov() – Regierungszuteilung (Governance-genehmigt)

3. **DCoinPrivate.sol** (ERC-777 + ZK-Proofs)
   - sendPrivate() – Versteckte Beträge-Übertragung
   - verifyProof() – ZK-Proof-Validierung
   - burn() – 1% automatischer Burn

4. **IdentityRegistry.sol**
   - registerIdentity() – eID mit Konto verknüpfen
   - verifyIdentity() – Gültigkeit prüfen
   - revokeIdentity() – Kompromittierte Konten entfernen

5. **ResultAggregator.sol**
   - tally() – Stimmen zählen
   - publish() – Unveränderliche Ergebnisse
   - audit() – Verifizierung erlauben

6. **MultiSigWallet.sol** (5-von-9)
   - propose() – Transaktion einreichen
   - approve() – Unterzeichner-Genehmigung
   - execute() – Ausführen wenn 5+ Signaturen

**Sicherheit:**
- Externe Audits: CertiK oder OpenZeppelin (€50K-100K)
- Bug-Bounty-Programm: $10K-100K Belohnungen
- Time-Locked-Upgrades: 30-Tage-Verzögerung

────────────────────────────────────────────────────────
───────
4. FRONTEND STACK
────────────────────────────────────────────────────────
───────

**Mobile App:**
- Framework: React Native (iOS + Android)
- State-Management: Redux Toolkit
- Navigation: React Navigation
- Wallet: WalletConnect-Integration
- eID: react-native-nfc-manager

**Web-App:**
- Framework: Next.js (React)
- Hosting: Vercel (globales CDN)
- Wallet: MetaMask, WalletConnect
- Styling: Tailwind CSS

**Desktop:**
- Framework: Electron (Windows, Mac, Linux)
- Wrapper: Gleiche Codebasis wie Web-App

────────────────────────────────────────────────────────
───────
5. BACKEND INFRASTRUKTUR
────────────────────────────────────────────────────────
───────

**API-Schicht:**
- Runtime: Node.js + Express
- API-Typ: GraphQL (flexible Queries)
- Rate-Limiting: DDoS-Schutz
- Authentifizierung: JWT + eID

**Datenbank:**
- PostgreSQL: Relationale Daten
- Redis: Caching, Sessions
- IPFS: Dezentrale Dateispeicherung

**Server:**
- Primäres Hosting: AWS/GCP
- Backup: Dezentrale Community-Nodes
- CDN: Cloudflare (DDoS-Schutz)

────────────────────────────────────────────────────────
───────
6. SICHERHEITSARCHITEKTUR
────────────────────────────────────────────────────────
───────

**5 Authentifizierungs-Schichten:**

1. **Staatlicher eID (Primär)**
   - Deutscher Personalausweis (NFC-Chip)
   - eIDAS-konform (EU-Standard)
   - Ein Konto pro Bürger (Sybil-Schutz)

2. **Passkeys (Backup)**
   - FIDO2/WebAuthn-Standard
   - PRF-fähige Geräte (iOS 17+, macOS 14+, YubiKey 5)
   - Biometrische Authentifizierung (FaceID, TouchID)

3. **Video-Ident (Fallback)**
   - Lizenzierter Anbieter
   - Biometrische Verifizierung (Gesicht + Liveness)
   - Für Nutzer ohne eID oder Passkey

4. **Multi-Sig (Governance)**
   - 5-von-9 Signaturen erforderlich
   - Unterzeichner global verteilt
   - Hardware-Security-Module (HSM)

5. **Verschlüsselung (Datenschutz)**
   - AES-256 (Daten im Ruhezustand)
   - TLS 1.3 (Daten während Übertragung)
   - Zero-Knowledge-Proofs (privatsphären-erhaltend)

**Datenfluss:**
```
Nutzer → App → GraphQL-API → Smart Contract → Blockchain
                                      → IPFS (Off-Chain)
                                      → Result Aggregator
                                      → Public Dashboard
```

────────────────────────────────────────────────────────
───────
7. TRIPLE-HYBRID-SICHERHEIT
────────────────────────────────────────────────────────
───────

**Schicht 1: Proof-of-Work (20% der Belohnungen)**
- Algorithmus: SHA-256 (quantenresistent)
- Leistungsbedarf: <50W pro Node (Laptop-freundlich)
- Nützliche Arbeit: Wissenschaft, Klimamodellierung, AI-Training
- ASIC-resistent

**Schicht 2: Proof-of-Stake (50% der Belohnungen)**
- Mindesteinsatz: 100 D-Coin
- Sperrfrist: 30/90/180/365 Tage
- APY: 5-15% (variabel)
- Governance-Rechte: 1 gestaketer Token = 1 Stimme

**Schicht 3: Proof-of-Participation (30% der Belohnungen)**
- Aktivitäten: Node betreiben, Abstimmen, Moderation, Bug-Reporting
- Keine Kapitalanforderung
- Ruf-System für langfristige Beitragende

────────────────────────────────────────────────────────
───────
8. QUANTENRESISTENZ-ROADMAP
────────────────────────────────────────────────────────
───────

**Phase 1 (2026-2028): Aktuelle Kryptografie**
- ECDSA-Signaturen (secp256k1)
- SHA-256 PoW (bereits quantenresistent)
- Multi-Sig-Schutz (5-von-9)

**Phase 2 (2028-2032): Quantenresistentes Upgrade**
- Gitterbasierte Signaturen (CRYSTALS-Dilithium)
- Hash-basierte Signaturen (SPHINCS+)
- Code-basierte Kryptografie (McEliece)

**Phase 3 (2032+): Post-Quanten-Standard**
- Vollständig quantenresistente Kryptografie
- PoW-Schicht als permanentes Backup
- Kontinuierliche Sicherheitsaudits

────────────────────────────────────────────────────────
───────
9. SKALIERBARKEIT
────────────────────────────────────────────────────────
───────

**Aktuelle Kapazität (Polygon):**
- 65.000 Transaktionen/Sekunde
- ~5 Millionen Stimmen/Tag möglich
- Kosten: ~€50.000/Tag bei voller Kapazität

**Wachstumsplan:**
- Phase 1 (2028): 10.000 Stimmen/Tag (kommunaler Pilot)
- Phase 2 (2029): 100.000 Stimmen/Tag (Landesebene)
- Phase 3 (2030+): 5 Millionen Stimmen/Tag (national)

**Skalierungs-Lösungen:**
- Layer-2-Rollups (wenn nötig)
- Sidechains (für spezifische Regionen)
- Sharding (zukünftiges Ethereum-Upgrade)

────────────────────────────────────────────────────────
───────
10. ENTWICKLUNGS-ROADMAP
────────────────────────────────────────────────────────
───────

| Phase | Zeitraum | Budget | Meilensteine |
|-------|----------|--------|--------------|
| Phase 1 | 2026 | €30K-80K | Studie, Rechtsrahmen, GitHub-Repo |
| Phase 2 | 2027 | €150K-300K | Smart Contracts, MVP, Testnetz, Audit |
| Phase 3 | 2028 | €50K-100K | Kommunaler Pilot (1-3 Städte) |
| Phase 4 | 2029 | €100K-300K | Nationale Einführung, Bundestagswahl |

────────────────────────────────────────────────────────
───────
11. LIZENZ
────────────────────────────────────────────────────────
───────

© 2026 Marco Asam. Alle Rechte vorbehalten.

Lizenz: CC BY-NC-SA 4.0
https://creativecommons.org/licenses/by-nc-sa/4.0/

────────────────────────────────────────────────────────
───────
12. KONTAKT
────────────────────────────────────────────────────────
───────

E-Mail: Dcoinplattform@proton.me
GitHub: github.com/Antimaterium/Dcoin

„In Lak'ech – Ich bin ein anderes Du."
────────────────────────────────────────────────────────
───────

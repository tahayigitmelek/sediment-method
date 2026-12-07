# Locale: Turkish (`tr`)

Ready values for a vault whose note language is Turkish with canonical English technical terms. The `sediment-migrate` skill applies this file in Phase 2 when the human chooses Turkish. Values are copied into the vault's `STANDARDS.md` and used to translate the human-facing text of the scaffold.

## STANDARDS.md §2.1 Vault language

| Setting | Value |
|---|---|
| Note language | Turkish |
| Technical terms | English, canonical form from the glossary |
| Titles | Turkish sentence + canonical English terms, patterns below |
| Structural names | Turkish (§2.4 below) |
| Agent replies | The language the human writes in |

## STANDARDS.md §2.3 Language-specific rules

- A Turkish suffix attaches to an English term with an apostrophe: `index'te`, `race condition'ı`, `cache'lemek`.
- The suffix follows the pronunciation: `Postgres'te`, `Spring'de`, `Docker'da`. If a technology name has already been used with a suffix in the vault (`SQL'de` / `SQL'da`), reuse that spelling.
- Technology names in titles take the suffix as part of the sentence: `Spring'de`, `Postgres'te`, `Kafka'ya`.

## STANDARDS.md §2.4 Structural names

| Canonical | In this vault |
|---|---|
| `Applications` | `Uygulamalarda` |
| `Capture` | `Yakala` |
| `Now` | `Şimdi` |
| `Other` | `Diğer` |
| `Done` | `Tamamlananlar` |
| `Open items` | `Açık kalanlar` |
| `Extracted` | `Çıkarılan notlar` |

## STANDARDS.md §3.1 Title patterns

| `type` | Pattern | Example |
|---|---|---|
| `concept` | `<Kavram>` or `<Kavram> nasıl çalışır` | `Race condition`, `B-tree index nasıl çalışır` |
| `concept` (technology-specific) | `<Teknoloji>'de <kavram>` | `Postgres'te isolation level'lar ve race condition` |
| `howto` | `[<Teknoloji>'de] <iş> nasıl yapılır` | `Postgres'te yavaş query nasıl bulunur` |
| `troubleshooting` | `<Belirti> neden …` | `Docker build cache neden invalidate oluyor` |
| `snippet` | `<Dil>'de <ne yapar>` | `Python'da exponential backoff ile retry decorator` |
| `comparison` | `<A> vs <B> ne zaman hangisi` | `REST vs gRPC ne zaman hangisi` |
| `decision` | `<Proje> için <seçim> kararı` | `Order service için queue olarak SQS kararı` |
| `reference` | `<Konu> cheat sheet` | `Git cheat sheet` |
| `log` | `YYYY-MM-DD <konu>` | `2026-11-28 payment service double charge debug` |

Unique-title example: `Giriş` → `Kafka'ya giriş`. Search alias example: `Spring'de race condition nasıl önlenir` → `spring race condition`.

## STANDARDS.md §8 Glossary: "Do not use" column

| Canonical | Do not use | Note |
|---|---|---|
| database | veritabanı | |
| index | dizin | |
| column | sütun, kolon | |
| table | tablo | |
| query | sorgu | |
| transaction | işlem | |
| race condition | yarış durumu | |
| thread | iş parçacığı | |
| lock | kilit | |
| cache | önbellek | Verb: `cache'lemek` |
| queue | kuyruk | |
| deploy | dağıtım, yayına alma | Verb: `deploy etmek` |
| request / response | istek / yanıt | |
| authentication | kimlik doğrulama | |
| authorization | yetkilendirme | |
| dependency | bağımlılık | |
| framework | çatı | |
| library | kütüphane | |

## Template headings

| Template | English | Turkish |
|---|---|---|
| Concept | Summary · How it works · When to use / not to use · Example · Applications | Özet · Nasıl çalışır · Ne zaman kullanılır / kullanılmaz · Örnek · Uygulamalarda |
| Howto | Goal · Steps · Verify · Pitfalls | Amaç · Adımlar · Doğrulama · Tuzaklar |
| Troubleshooting | Symptom · Cause · Fix · How to verify | Belirti · Sebep · Çözüm · Nasıl doğrulanır |
| Snippet | What it does · Code · Usage | Ne yapar · Kod · Kullanım |
| Comparison | Short answer · Comparison · When to use which (table: Criterion) | Kısa cevap · Karşılaştırma · Ne zaman hangisi (tablo: Kriter) |
| Decision | Context · Decision · Options considered · Consequences | Bağlam · Karar · Değerlendirilen seçenekler · Sonuçlar |
| Reference | Command / setting · What it does | Komut / ayar · Ne yapar |
| Research | Why I am curious · Questions · Findings · Sources · Open items | Neden merak ettim · Sorular · Bulgular · Kaynaklar · Açık kalanlar |
| AI Draft | Summary · How it works · Sources | Özet · Nasıl çalışır · Kaynaklar |
| AI Chat Import | The question I asked · The answer in short · Code / examples · To verify | Sohbette sorduğum soru · Cevabın özü · Kod / örnekler · Doğrulanacaklar |
| Daily Log | Today · Learned · For the inbox · Extracted | Bugün · Öğrendiklerim · Inbox'a atılacaklar · Çıkarılan notlar |
| Debug Log | Symptom · Environment · What I tried · Root cause · Fix · Extracted | Belirti · Ortam · Denediklerim · Kök sebep · Çözüm · Çıkarılan notlar |

Callout texts:
- AI Draft: `> [!ai] Bu not AI tarafından taslak olarak yazıldı. Okuyup doğruladığında `status` alanını güncelle.`
- AI Chat Import: `> [!ai] Bu not bir AI sohbetinden aktarıldı. Kaynak sohbet: `ai_source`. Okuyup doğruladığında `status` alanını güncelle.`

## System files

Translate the prose of `Home.md`, `Dashboard.md`, `Research Inbox.md` and `Research Backlog.md` into Turkish, keeping file names, links, `query` blocks and the structural names above. Reference wording for the key lines:

| File | Line |
|---|---|
| Home | `> Vault'un giriş noktası. Buradan bir alan haritasına, oradan konu haritalarına ve notlara inersin.` |
| Research Inbox | `> Araştırmak istediğin konuları buraya **düşünmeden** yaz: telefondan, aceleyle, yarım cümleyle. Başlık, format ya da yer düşünme.` · `**Tek kural:** Bir satır, bir konu. İstersen `—` ile neden merak ettiğini ekle.` |
| Research Backlog | `> Araştırmak istediğin konuların temiz listesi. Not değil, bir yapılacaklar listesi. Her madde, henüz yazılmamış bir notun **başlığıdır**.` · item format `- [ ] [[Not başlığı]] — neden merak ettin, tek satır` |
| Dashboard | Headings: `Inbox (settle bekleyenler)` · `Raw notlar` · `AI generated` · `Mixed` · `Origin eksik` · `Bedrock` · `Açık sorular` |

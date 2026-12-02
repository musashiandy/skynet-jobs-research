# Article cover illustrations

> Historical preparation status below. Superseded for publication authorization and timing by the [December 1 weekly release plan](../../../data-notes/2026-12-01-weekly-article-release.md). The November 20 preparation manifest preserves its original hashes.

Current availability, December 1: robotics is [published](https://jobs.skynetproxy.com/analysis/robots-beyond-the-humanoid-demo) (article date November 27, actual release December 1). Six more installments are scheduled December 4–January 8; see the release plan above.

Created November 9, 2026 using the built-in **image_gen** tool and the imagegen skill. Current status: **cover 01 published November 18; covers 02–03 released November 20 with their articles; seven covers unpublished**.

Ten distinct editorial concepts accompany the [full article drafts](../drafts/README.md). The palette follows the existing Skynet Jobs covers: charcoal/navy with cyan/teal and restrained amber. The illustrations have no article text, logos, statistical labels, or imitation data charts.

## Assets and concepts

| Asset | Article concept |
| --- | --- |
| `01-why-the-jobs-numbers-disagree.webp` | Optical prisms separate perspectives on the labor market |
| `02-tech-hiring-entry-level.webp` | Access to the first steps of a career staircase |
| `03-banking-ai-attribution.webp` | Inspecting the separate mechanisms inside restructuring |
| `04-ai-and-the-longer-workday.webp` | Saved time flowing into additional work and coordination |
| `05-coding-productivity-reset.webp` | Raw output passing inspection before becoming useful work |
| `06-healthcare-paperwork.webp` | Paperwork relief creating room for a conversation |
| `07-legal-ai-economics.webp` | The allocation of value among expertise, time, and clients |
| `08-robots-beyond-the-demo.webp` | Practical material handling and industrial automation |
| `09-freelance-volume-and-value.webp` | Assignment volume and the value of completed projects |
| `10-beyond-just-reskill.webp` | A career bridge requiring several tangible supports |

## Provenance and use

- [Full prompt set](generation-prompts.json) records a separate prompt for each cover and the common art direction.
- WebP assets are compressed from generated PNG outputs without changing their visual content. Original generator outputs remain in the generator's default storage; the project consumes the copies in this directory.
- [Asset manifest](asset-manifest.json) records final dimensions, byte sizes, and SHA-256 checksums.
- Draft frontmatter supplies relative cover paths, descriptive alt text, and an explicit AI-illustration caption.
- These are conceptual editorial illustrations, not photographs of actual people, institutions, products, or reported deployments. They are not research evidence, workflow diagrams, or medical instructions.
- The local Vite review server reads the files directly from this directory. Cover 01 was copied byte-for-byte to the website for its [November 18 article](https://jobs.skynetproxy.com/analysis/ai-is-spreading-why-jobs-numbers-disagree); covers 02 and 03 are copied byte-for-byte for the November 20 release. The other seven remain outside production builds pending separate publication decisions.

Review at [http://localhost:8080/analysis/review](http://localhost:8080/analysis/review). Use **Refresh files** to pick up metadata changes. The local page displays covers in the article cards and above each article's text.

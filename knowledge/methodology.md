# AEO & GEO Audit Methodology

A practical four-pillar framework for repeatable, bias-resistant AI search audits (incorporating public best practices and conceptual distinctions acknowledged from MIT-licensed `wespreadjam/openaeo` and `Illyism/seo-skills`).

## 1. Split Category Words vs. Buyer Words
- **Category words** use industry terms spoken by informed buyers (for example *"best API monitoring tool"*).
- **Buyer words** describe the underlying problem without mentioning the product category (for example *"how to catch silent webhook failures before customers report them"*).
- Keep **branded queries** strictly separate from unbranded discovery scoring; use branded prompts to verify factual accuracy and spot name collisions.

## 2. Separate Mentions, Citations, and Recommendations
1. **Mention:** The brand name appears in answer prose (strip raw URLs and inline citation labels before matching so domain links are not double-counted as prose mentions).
2. **Citation:** The brand domain appears as a linked source.
3. **Recommendation:** The answer explicitly endorses the brand for the buyer scenario (record position order and identify **Vendorless** answers where no product is named).

## 3. Clean Context Isolation & Name-Collision Filtering
- Run test prompts from an isolated environment (empty folder or temporary chat) so project instructions or chat memory never contaminate responses.
- Define a `not_confused_with` list whenever another company or common dictionary word shares the brand name, excluding matches surrounded by the unrelated entity's domain or terms.
- Remember that consumer AI web apps behave differently from raw stateless API completions; always label the exact collection surface and date.

## 4. Disciplined Post-Change Measurement
- Batch related technical fixes cleanly, record the ship date, and avoid overlapping on-page edits during the post-deployment observation window so cause and effect stay separable.
- Filter automated query noise when inspecting search console impressions, and separate core search indexing changes from external off-site campaigns.

# Intake Questionnaire

Use this questionnaire to collect only the information needed to create a strong first dummy page. Ask it conversationally, but keep the field order stable so another agent can normalize the result.

## User-facing questions

Ask these in one batch when the information is not already present:

1. **Nama yang ingin ditampilkan:**
2. **Profesi atau peran utama:**
3. **Spesialisasi atau niche:**
4. **Keahlian utama:** sebutkan 3–6 poin.
5. **Siapa target audiens atau calon kliennya?**
6. **Layanan, produk, atau tipe pekerjaan yang ingin ditonjolkan:**
7. **Proyek, pengalaman, tulisan, atau karya yang boleh dijadikan contoh?** Jika belum ada, gunakan dummy.
8. **Lokasi atau area kerja:** boleh dikosongkan.
9. **Tujuan utama website:** mendapatkan klien, memperkenalkan diri, mencari kerja, membangun personal brand, atau lainnya.
10. **Bahasa halaman:** Indonesia, English, atau bilingual.
11. **Pilihan style:** pilih 1–10 dari katalog atau tulis `Custom`.
12. **Ada warna, website referensi, font, atau elemen yang ingin dihindari?**
13. **Tiga kata yang menggambarkan karakter atau suasana yang diinginkan:** misalnya tenang, tajam, eksperimental.
14. **Website ini jangan sampai terlihat seperti apa?** misalnya template startup, dashboard, terlalu ramai, terlalu formal.
15. **Ada objek, material, tempat, budaya, atau referensi visual yang terasa dekat dengan dirinya?** boleh dikosongkan.

Add these only when useful:

- preferred CTA label;
- pronouns or preferred way to be addressed;
- social platforms to show;
- accessibility preferences;
- desired page length: one-page, compact profile, or long-form portfolio.
- a visual motif or material that can become a page signature.

## Defaults for skipped fields

Use these defaults without asking another blocking question:

| Field | Safe dummy default |
|---|---|
| Display name | `Your Name` or the supplied name |
| Profession | `Independent Professional` |
| Specialty | `Selected focus area` |
| Audience | `People and teams looking for thoughtful expertise` |
| Location | `Based in Indonesia · Available remotely` |
| Contact email | `hello@example.com` |
| WhatsApp | `+62 812-0000-0000` |
| Social links | `#` with an `Edit link` note |
| Projects | Three fictional entries clearly marked `Sample project` |
| Testimonials | Omit by default; add only as `Dummy testimonial` |
| Metrics | Omit by default; never invent impressive numbers casually |

Do not present defaults as facts. Keep them in an obvious content/config area for editing.

## Normalized working profile

Use this shape internally or as a local content model. Adapt the syntax to the target stack; the field meanings should remain stable.

```json
{
  "displayName": "Your Name",
  "profession": "Independent Professional",
  "specialty": "Selected focus area",
  "skills": ["Skill one", "Skill two", "Skill three"],
  "audience": "People and teams looking for thoughtful expertise",
  "services": ["Service one", "Service two", "Service three"],
  "projects": [
    {
      "title": "Sample project one",
      "type": "Dummy case study",
      "summary": "Fictional project summary. Edit before publishing.",
      "tags": ["Sample", "Edit me"]
    }
  ],
  "location": "Based in Indonesia · Available remotely",
  "shortBio": "A fictional introductory bio created as an editable starting point.",
  "goal": "Build a credible first personal web presence",
  "language": "id",
  "contact": {
    "email": "hello@example.com",
    "whatsapp": "+62 812-0000-0000",
    "socialLinks": [{ "label": "LinkedIn", "href": "#" }]
  },
  "styleChoice": "Custom or catalog number"
}
```

## Intake behavior

- If the user provides an unstructured paragraph, extract the fields and ask only for missing decisions.
- If the user answers `terserah`, choose a style based on profession and state that it was agent-selected.
- If the user says the result is only for exploration, increase the visual boldness but keep dummy labels.
- If the user gives no mood or reference, derive a visual thesis from profession, audience, and purpose; do not fall back to a generic SaaS layout.
- If the user says the page will be published, keep placeholders until they explicitly replace them with verified details.
- Do not ask the user for passwords, API keys, payment data, or private identifiers.

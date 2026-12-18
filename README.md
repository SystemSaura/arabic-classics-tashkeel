# Classical Arabic with Full Tashkeel: 15 classics, 28,000 fully vowelled words

Fifteen passages from classics of Arabic literature and Islamic scholarship, each about 1,900 words, with every word fully vowelled, case endings included. They were prepared by [Rehla](https://rehla.online), a free Arabic library, to be read aloud by text-to-speech, and are shared here for anyone working on Arabic diacritization, speech or reading tools.

Fully vowelled classical text is hard to find in clean, open form: most of what is online is either bare, partly vowelled, or locked inside scanned books. These passages are plain UTF-8 text, ready to use.

## The texts

| # | Book | Author | Words | Full book on Rehla |
|---|---|---|---|---|
| 01 | كليلة ودمنة, Kalila wa Dimna | Ibn al-Muqaffa (d. 759) | 1,943 | [Read](https://rehla.online/books/كليلة-ودمنة-2) |
| 02 | ألف ليلة وليلة, One Thousand and One Nights | Anonymous | 1,898 | [Read](https://rehla.online/books/ألف-ليلة-وليلة) |
| 03 | الأجنحة المتكسرة, The Broken Wings | Khalil Gibran (d. 1931) | 1,947 | [Read](https://rehla.online/books/الأجنحة-المتكسرة) |
| 04 | رياض الصالحين, Riyad al-Salihin | al-Nawawi (d. 1277) | 1,736 | [Read](https://rehla.online/books/رياض-الصالحين) |
| 05 | حي بن يقظان, Hayy ibn Yaqzan | Ibn Tufayl (d. 1185) | 1,914 | [Read](https://rehla.online/books/حي-بن-يقظان-3) |
| 06 | قصص الأنبياء, Stories of the Prophets | Ibn Kathir (d. 1373) | 1,883 | [Read](https://rehla.online/books/قصص-الأنبياء-2) |
| 07 | صيد الخاطر, Sayd al-Khatir | Ibn al-Jawzi (d. 1201) | 1,949 | [Read](https://rehla.online/books/صيد-الخاطر) |
| 08 | السيرة النبوية, The Prophetic Biography | Ibn Hisham (d. 833) | 1,885 | [Read](https://rehla.online/books/السيرة-النبوية-لابن-هشام) |
| 09 | الأربعون النووية, The Forty Hadith | al-Nawawi (d. 1277) | 1,723 | [Read](https://rehla.online/books/الأربعون-النووية) |
| 10 | كتاب الأذكياء, The Book of the Clever | Ibn al-Jawzi (d. 1201) | 1,854 | [Read](https://rehla.online/books/كتاب-الأذكياء) |
| 11 | وحي القلم, Wahy al-Qalam | Mustafa Sadiq al-Rafii (d. 1937) | 2,010 | [Read](https://rehla.online/books/وحي-القلم-2) |
| 12 | الداء والدواء, The Disease and the Cure | Ibn Qayyim al-Jawziyya (d. 1350) | 1,927 | [Read](https://rehla.online/books/الجواب-الكافي-لمن-سأل-عن-الدواء-الشافي-الداء-والدواء) |
| 13 | الشمائل المحمدية, al-Shamail al-Muhammadiyya | al-Tirmidhi (d. 892) | 1,927 | [Read](https://rehla.online/books/الشمائل-المحمدية-والخصائل-المصطفوية) |
| 14 | الفوائد, al-Fawaid | Ibn Qayyim al-Jawziyya (d. 1350) | 1,871 | [Read](https://rehla.online/books/الفوائد-4) |
| 15 | العقد الفريد, The Unique Necklace | Ibn Abd Rabbih (d. 940) | 1,875 | [Read](https://rehla.online/books/العقد-الفريد) |

`metadata.csv` has the same table, with a note on every change made to a text.

## How the vowelling was done

Each passage is one continuous stretch of the book, most from its opening chapters, ending at a natural break near 1,900 words. It opens with one line naming the book and, where known, its author.

The full vowelling, case endings included, was written by an AI model (Claude, by Anthropic) following one set of rules for all fifteen texts:

1. Quran verses are vowelled exactly as in the Hafs mushaf.
2. Numbers, ﷺ and the abbreviations of hadith chains (ثنا، أنا) are written out in words, so the text reads aloud as written.
3. Punctuation is added where a reader would pause, so no stretch runs past about 30 words.
4. Brackets, quotation marks, Latin letters and digits are removed.

Every word was then checked by script to carry its vowels. The texts have not been proofread by a scholar, so treat them as a strong first draft: good for training and testing, not a reference edition. Where our copy of a book had dropped a word, it was restored from the known text, and each case is listed in `metadata.csv`.

## License and credit

The books themselves are in the public domain. The vowelling and edits are released under [Creative Commons Attribution 4.0](LICENSE): use them for anything, including commercial work, as long as you credit Rehla with a link:

> Vowelled texts by [Rehla](https://rehla.online), CC BY 4.0.

```bibtex
@misc{rehla_tashkeel_2026,
  title  = {Classical Arabic with Full Tashkeel: 15 passages from Arabic classics},
  author = {{Rehla}},
  year   = {2026},
  url    = {https://rehla.online},
  note   = {Dataset, CC BY 4.0}
}
```

## بالعربية

خمسة عشر نصًّا من أمهات الكتب العربية، كل نص نحو ١٩٠٠ كلمة، مشكولة شكلًا تامًّا مع علامات الإعراب، أعدّتها [مكتبة رحلة](https://rehla.online) لتُقرأ بالصوت، ونشاركها مجانًا لكل من يعمل على التشكيل الآلي أو تحويل النص إلى كلام. الآيات مشكولة كما في مصحف حفص، والنصوص مراجعة آليًّا لا يدويًّا. اقرأ الكتب كاملة على [رحلة](https://rehla.online/islamic).

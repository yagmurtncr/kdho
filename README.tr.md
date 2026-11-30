# kdho: Türkçe konuşma tanıma için daha adil bir hata ölçüsü

**"Gelmedi" yerine "geldi" demek anlamı tersine çevirir. "Evlerde" yerine "evlerden" demek ise küçük bir kaymadır. Standart ölçü (WER) ikisini aynı hata sayar. KDHO saymaz.**

[![tests](https://github.com/yagmurtncr/kdho/actions/workflows/tests.yml/badge.svg)](https://github.com/yagmurtncr/kdho/actions/workflows/tests.yml)
[![PyPI](https://img.shields.io/pypi/v/kdho)](https://pypi.org/project/kdho/)
[![Hugging Face demo](https://img.shields.io/badge/%F0%9F%A4%97%20demo-yagmurtuncer%2Fkdho-yellow)](https://huggingface.co/spaces/yagmurtuncer/kdho)

[English](README.md) · **Türkçe**

## Bu nedir?

Bir konuşma tanıma sistemi sesi yazıya çevirdiğinde, ne kadar yanıldığını genelde **kelime hata oranı (WER)** ile ölçeriz: her yanlış kelime 1 puan. Bu İngilizce için işe yarar; ama Türkçede kelimeler bir kök ve arkasına eklenen eklerden oluşur. Bu yüzden bir kelime "neredeyse doğru" da olabilir, "tamamen yanlış" da:

| Doğrusu | Sistemin çıktısı | Ne oldu | WER | KDHO |
|---|---|---|---|---|
| evlerde geldik | evlerden geldik | tek bir hâl eki farklı | tam hata | **küçük hata** (0,125) |
| ali eve geldi | ali eve gelmedi | anlam tersine döndü (olumsuzluk) | tam hata | **tam hata** (0,333) |
| bu kitapları ... | bu kitabı ... | kök aynı, ekler farklı | tam hata | **kısmi hata** |

**KDHO** (*Kök ve Ek Duyarlı Hata Oranı*) her yanlış kelimenin içine bakar: kök aynı, ekler farklıysa daha az ceza verir; kök farklıysa ya da olumsuzluk ters dönmüşse tam ceza verir. WER'in yerine doğrudan kullanılabilir, tek bir `pip install` ile kurulur ve Hugging Face `evaluate` üzerinden de kullanılabilir.

## Nasıl çalışır?

![KDHO nasıl puanlar](docs/images/how_it_works_tr.svg)

| Durum | Ceza |
|---|---|
| kelimeler aynı | 0 |
| kökler farklı | 1 |
| olumsuzluk farklı (*-mA*, *-(y)AmA*, *değil*) | 1 |
| kelimelerden biri çözümlenemiyor | 1 |
| kök aynı, ekler farklı | λ · d_M (ek etiketleri arasındaki normalize düzenleme uzaklığı, λ = 0,5) |

Silme ve ekleme 1 puandır ve ceza hizalamanın içinde kullanılır; bu yüzden **0 ≤ KDHO ≤ WER** her zaman geçerlidir. Tüm puanlar hata oranıdır: **düşük olan daha iyidir**.

## İnsan yargısıyla örtüşüyor mu?

Dengeli bir Türkçe test setinde denendi (7 kaynak × 743 ifade, 14 açık konuşma tanıma modeli):

![Hangi ölçü insanlarla daha uyumlu](docs/images/human_agreement_tr.svg)

- KDHO, anlamın ne kadar değiştiğine dair insan puanlarıyla WER'den daha iyi örtüşüyor (ρ 0,83'e karşı 0,75; 48 çift).
- Olumsuzluk hatalarında KDHO, 3 bağımsız değerlendiricinin sıralamasıyla %78 oranında örtüşüyor; CER'de bu oran %52.
- 72.800 sistem çıktısında KDHO, olumsuzluk hatasını karakter sayısı eşit bir ek hatasından %97 oranında daha ağır sayıyor; CER %67.

## Dene

**Tarayıcıda:** [huggingface.co/spaces/yagmurtuncer/kdho](https://huggingface.co/spaces/yagmurtuncer/kdho). Doğru metni ve sistemin çıktısını yaz, puanı ve açıklamasını gör.

**Python'da:**

```bash
pip install kdho
```

```python
import kdho

kdho.kdho("ali eve geldi", "ali eve gelmedi")     # 0.333  olumsuzluk ters → tam hata
kdho.kdho("evlerde geldik", "evlerden geldik")    # 0.125  tek hâl eki yanlış → kısmi hata

kdho.score(references, hypotheses)                # derlem düzeyinde
# {'kdho': 0.113, 'wer': 0.128, 'cer': 0.070, 'n_sentences': 5200, 'n_ref_words': 61234}

kdho.score(references, hypotheses, verbalize_numbers=True, return_details=True)
# iki tarafta da rakamlar yazıya çevrilir (48 → kırk sekiz); 'ops' işlem türlerini sayar

for step in kdho.explain("bu kitapları yarın okumayacağım", "bu kitabı yarın okuyacağım").steps:
    print(step)
# ('equal', 'bu', 'bu', 0.0)
# ('affix', 'kitapları', 'kitabı', 0.25)
# ('equal', 'yarın', 'yarın', 0.0)
# ('negation', 'okumayacağım', 'okuyacağım', 1.0)
```

**Hugging Face `evaluate` ile:** `evaluate.load("yagmurtuncer/kdho")`

**Komut satırında:**

```bash
kdho explain "ali eve geldi" "ali eve gelmedi"
kdho score --ref refs.txt --hyp hyps.txt --numbers --details         # her satırda bir cümle
kdho score --jsonl outputs.jsonl --ref-key ref_norm --hyp-key hyp_norm
```

<details>
<summary><b>Seçenekler</b></summary>

| Parametre | Varsayılan | Anlamı |
|---|---|---|
| `lam` | 0.5 | kısmi ek cezasının ölçeği (0 = ek hatalarını yok say, 1 = orantılı tam ceza) |
| `normalize` | True | NFC, Türkçe küçük harf (I→ı, İ→i), noktalama temizliği; kelime içi kesme işareti (*Ankara'ya*) korunur |
| `verbalize_numbers` | False | rakamları Türkçe yazıya çevir: *%50* → *yüzde elli*, *1990'da* → *bin dokuz yüz doksanda* |
| `return_details` | False | işlem türlerine göre sayıları ekle |

Yardımcı fonksiyonlar: `kdho.normalize_text`, `kdho.turkish_lower`, `kdho.verbalize_numbers`, `kdho.number_to_words`, `kdho.substitution_cost`, `kdho.analyze`.
</details>

<details>
<summary><b>Notlar</b></summary>

- Biçimbirim çözümlemesi [Zeyrek](https://github.com/obulat/zeyrek) 0.1.3 (sabitlenmiş sürüm) ile yapılır. `kdho`, bu sürümün üç sorununu içe aktarılırken düzeltir: geçmişe bağlı çözümlemeler, bilinmeyen kelimeler için sahte `Unk` çözümlemesi ve kararsız aday sırası. Sonuçlar deterministiktir.
- Çözümleme bağlamdan bağımsızdır; yazım varyantları (*olacak/olucak*) ve eş anlamlılar tam hata sayılır.
- İlk çağrı, eksikse NLTK'nin `punkt` modelini indirir. Bu başarısız olursa (çevrimdışı, proxy) `kdho` her kelimeyi sessizce çözümlenemez saymak yerine açık bir hata verir. Elle kurmak için: `python -m nltk.downloader punkt punkt_tab`.
</details>

## İlgili

- [Türkçe ASR Leaderboard](https://huggingface.co/spaces/yagmurtuncer/turkish-asr-leaderboard): açık Türkçe konuşma tanıma modellerinin WER, CER ve KDHO ile sıralaması
- [TurkASR-Bench](https://huggingface.co/datasets/yagmurtuncer/turkasr-bench): doğrulamada kullanılan dengeli test seti

## Atıf

```bibtex
@misc{kdho2026,
  title = {KDHO: A Root- and Affix-Aware Error Rate for Turkish Speech Recognition},
  year  = {2026},
  note  = {Under review}
}
```

Lisans: Apache-2.0.

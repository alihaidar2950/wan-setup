# Make AI videos with Wan 2.2 and LTX-2.5 on RunPod

**The full guide is now at [iqan.io/g/wan](https://iqan.io/g/wan), in Arabic and English.** It's easier to read on a phone, and it's the version I keep up to date.

<div dir="rtl">

**الدليل الكامل صار عـ [iqan.io/g/wan](https://iqan.io/g/wan)، بالعربي والإنكليزي.** أسهل للقراءة عالتلفون، وهونيك بحدّثو.

</div>

Rent a strong graphics card by the hour and run a free video model on it. You pay for the time you use, not for each clip. This page is the short version.

> We ran this setup in November 2026. RunPod has changed some screens since, so the steps were rewritten on 25 December 2026 from its current instructions. We haven't run the new version from start to finish, so a button may look different.

---

## بالعربي

<div dir="rtl">

استأجر كرت شاشة قوي بالساعة، وشغّل عليه موديل فيديو ببلاش. بتدفع عالوقت يلّي بتستعملو، مش عكل فيديو.

**قدّي بيكلّف؟**

- **كرت الشاشة:** ١٫٣٩ دولار بالساعة لـRTX 5090، بس وقت يكون شغّال.
- **التخزين:** ٩ دولار بالشهر لـ١٠٠ جيغا. بتضلّ تدفعن لتمحيه، حتى لو الكرت مطفي.
- **الفيديو الواحد:** شي دقيقتين لفيديو ٥ ثواني لمّا جرّبناه.

**الخطوات**

1. **الحساب:** اعمل حساب على [RunPod](https://www.runpod.io) وحطّ فيه ١٠ دولار أو أكتر.
2. **التخزين:** افتح **Storage** ونقّي **New Network Volume**. نقّي data center فيه RTX 5090، وخلّيه **Standard**، وحطّ الحجم ١٠٠ جيغا.
3. **الجهاز:** افتح **Pods** ونقّي **Deploy**. نقّي التخزين تبعك، وبعدا **RTX 5090** والـ[template الرسمي تبع ComfyUI](https://console.runpod.io/hub/template/comfyui?id=cw3nka7d08).
4. **كلمة السر:** نقّي **Edit Template**، وافتح **Environment Variables**، وحطّ لـ`COMFYUI_PASSWORD` كلمة سر من ١٢ حرف أو أكتر. بلاها ComfyUI ما بيفتح. بعدا نقّي **Deploy On-Demand**.
5. **افتح ComfyUI:** نقّي **Connect**، وبعدا الزرّ تبع port **8188**. حطّ أي username، وكلمة السر تبعك. أوّل مرّة ممكن ياخد لـ٣٠ دقيقة ليفتح.
6. **نزّل الموديل:** افتح **Templates** ونقّي **Wan 2.2 14B Text to Video**. كبوس **Download to Pod**، مش **Download** العادية، لأنو بتنزّل ٣٨ جيغا عكمبيوترك إنت.
7. **اعمل فيديو:** حطّ الـwidth ‏720 والـheight ‏1280، وشغّل `enable_turbo_mode`، وحطّ prompt، وكبوس **Run**.
8. **نزّل الفيديو** من **Assets**، وبعدا ارجع عـ**Pods** وكبوس **Stop**.

⚠️ **ما تنسى توقّف الـpod.** إذا نسيت، بتضلّ تدفع حقّ الكرت حتى لو ما عم يعمل شي. وإذا خلصت نهائياً، امحي الـpod وبعدا التخزين.

**بدّك صوت كمان؟** زيد LTX-2.5. بدّو ١٥٠ جيغا تخزين، وتوافق عالشروط على [Hugging Face](https://huggingface.co/Lightricks/LTX-2.5)، وtoken نوعو **Read**. الحجم للفيديو بالطول: 704 × 1280. الخطوات بـ[الدليل الكامل](https://iqan.io/g/wan).

</div>

---

## English

**What it costs**

- **The graphics card:** $1.39 an hour for an RTX 5090, only while it's on.
- **Storage:** $9 a month for 100 GB. You pay for it until you delete it, even with the card off.
- **A clip:** about 2 minutes for 5 seconds of video when we ran it.

**Steps**

1. **Account:** sign up at [RunPod](https://www.runpod.io) and add at least $10 of credit.
2. **Storage:** open **Storage** and choose **New Network Volume**. Pick a data center that has the RTX 5090, choose **Standard**, and set the size to 100 GB.
3. **Machine:** open **Pods** and choose **Deploy**. Pick your storage, then **RTX 5090** and the official [ComfyUI template](https://console.runpod.io/hub/template/comfyui?id=cw3nka7d08).
4. **Password:** choose **Edit Template**, open **Environment Variables**, and set `COMFYUI_PASSWORD` to a password of 12 characters or more. Without it, ComfyUI won't start. Then choose **Deploy On-Demand**.
5. **Open ComfyUI:** choose **Connect**, then the button for port **8188**. Type any username, and your password. The first start can take up to 30 minutes.
6. **Download the model:** open **Templates** and choose **Wan 2.2 14B Text to Video**. Press **Download to Pod**, not the plain **Download** button, which saves 38 GB to your own computer.
7. **Make a video:** set the width to 720 and the height to 1280, turn on `enable_turbo_mode`, paste a prompt and press **Run**.
8. **Save it** from **Assets**, then go back to **Pods** and press **Stop**.

⚠️ **Don't forget to stop the pod.** If you do, you keep paying for the card, even when it's doing nothing. When you're finished for good, delete the pod, then the storage.

**Want sound too?** Add LTX-2.5. It needs 150 GB of storage, its terms accepted on [Hugging Face](https://huggingface.co/Lightricks/LTX-2.5), and a **Read** token. The size for an upright video is 704 × 1280. The steps are in the [full guide](https://iqan.io/g/wan).

A prompt to try:

```text
Slow-motion coffee pouring into a ceramic cup, morning window light, steam rising, shallow depth of field, the camera slowly moves closer.
```

**Good to know**

- It's good at products, food, places, nature and backgrounds. Faces up close often change during the clip.
- Wan 2.2 is free for any use, including client work. LTX-2.5 is free for companies that make less than $10 million a year.
- Keep the password and the token to yourself.

---

Wan is made by Alibaba and LTX by Lightricks. This guide isn't affiliated with them, RunPod or ComfyUI. Check [RunPod's prices](https://www.runpod.io/pricing) before you start.

Made by [@alihaidar.dev](https://www.instagram.com/alihaidar.dev/).

---

### What next? · شو بعد؟

- ⭐ Star this repo if it helped, so more people find it.
- Follow [@alihaidar.dev](https://www.instagram.com/alihaidar.dev/) on Instagram or [TikTok](https://www.tiktok.com/@alihaidar.dev) for the next free guide.
- All my free guides: [iqan.io/guides](https://iqan.io/guides) and [github.com/alihaidar2950](https://github.com/alihaidar2950?tab=repositories)

<div dir="rtl">

إذا فادك، حطّ ⭐ عالـrepo، وتابعني عَ [إنستغرام](https://www.instagram.com/alihaidar.dev/) أو [تيك توك](https://www.tiktok.com/@alihaidar.dev) لتوصلك الأداة الجاية ببلاش.

</div>

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/hero-dark-mobile.svg">
  <source media="(max-width: 600px)" srcset="assets/hero-light-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Wessam Aldeen Anas Obaid, Computer Science student at Elsewedy University of Technology, focused on AI. A stack of five layers: AI models, apps, services and data, cloud, devices.">
</picture>
</p>

I'm a fourth-year Computer Science student at Elsewedy University of Technology. My focus is AI, and I also build the software around it: mobile apps, backends, security tools and embedded devices.

[LinkedIn](https://www.linkedin.com/in/wessam-obaid-aa4590425) · [wessam.obaid04@gmail.com](mailto:wessam.obaid04@gmail.com)

## What I do

- **AI and machine learning** · Fine-tuning medical vision-language models with LoRA, cleaning large image and text datasets, and testing models on data they have never seen.
- **Mobile apps** · Flutter apps in Arabic and English, laid out right to left, with light and dark themes and automated tests.
- **Backend and data** · APIs in Node.js and FastAPI on MongoDB and SQLite, with password hashing and rate limiting.
- **Security and testing** · Password auditing in the browser, and automated browser tests in Selenium.
- **Embedded systems and games** · ESP32 firmware in C++, and 3D games in Unity and C#.

## Featured work

### MedVision AI

A platform that drafts chest X-ray reports for a doctor to edit and approve. Graduation project with a team of nine, and I work on the AI and the data. In development, and not clinically validated.

- **Data** · We cleaned three public datasets from 351,562 studies down to 168,331, and split them so no patient appears in both training and test.
- **Models** · I fine-tuned Microsoft's UniRG-CXR with LoRA on the FORA dataset. On 3,000 unseen studies, accuracy rose from 54.0% to 63.8%, and detection of abnormal cases from 43.5% to 57.3%.
- **Evaluation** · We count the diseases a report misses, not only how well it reads. That decides which version we keep.

`Python` `PyTorch` `Transformers` `LoRA` `Kaggle` `Modal`

### Raha · راحه

<p><img src="assets/raha.jpg" width="100%" alt="Two screenshots of the Raha home screen in Arabic, in light and dark mode. The headline reads: Damascus is up late, and you can relax."></p>

A food and coffee delivery app for Damascus, Arabic first. The accounts server is plain Node.js and SQLite with no external packages, and 23 tests cover the app, including a full guest order. In development.

`Flutter` `Dart` `Node.js` `SQLite`

### Beit Sitti · بيت ستّي

<p><img src="assets/beit-sitti.jpg" width="100%" alt="Two pictures. On the left, a grandmother kisses the young Siraj on the cheek in a Damascus courtyard at sunset. On the right, Siraj as a small smiling flame in a red scarf, on a patterned tile floor."><br><sub>Left: Sitti and Siraj in the intro film, made with AI tools. Right: Siraj the flame, the playable character, in Unity.</sub></p>

A 3D adventure game set in old Damascus. Siraj returns to a grandmother who is losing her memories, and restores them one world at a time, with no killing. The house and two of the three worlds are built so far.

- **Built in code** · Editor scripts generate each scene, so any world can be rebuilt after a change.
- **Tested by a bot** · An automated player runs from the house through the first world and checks each step.
- **AI in the pipeline** · Generative tools made the Arabic voices, the intro film and the memory pictures. I also used Claude for code and planning.

`Unity` `C#` `URP` `Blender` `Python` `ElevenLabs`

## More projects

**AI and computer vision**

- **Smile Classifier** · Trains a CNN from scratch and fine-tunes MobileNetV2 on generated face drawings, to compare the two approaches. `Python` `TensorFlow`
- **Cartoon Filter** · A desktop app that turns a photo into a cartoon, in color or black and white, using edge detection and smoothing. `Python` `OpenCV`

**Mobile, web and backend**

- **Marketplace** · A buying and selling app with accounts, product listings, favorites, a cart, orders and chat. `Flutter` `Firebase`
- **Clothing Store API** · Products, carts, orders and accounts, with bcrypt password hashing and JWT sign-in. `FastAPI` `MongoDB`
- **Smart Campus Navigation** · An interactive map that helps new students find their way around the university. Team project. `JavaScript` `HTML`

**Security and testing**

- **Sentinel** · Audits a password in the browser. The breach check sends only the first 5 characters of the password's hash to Have I Been Pwned. `JavaScript` `zxcvbn`
- **Car Showroom Tests** · Browser tests for the checkout and payment form of a car sales site, with a Postman collection. `Python` `Selenium` `Postman`

**Systems and embedded**

- **Smart Parking Gate** · Opens for cars on either side, tells entry from exit by which infrared sensor fires first, and syncs the count to Firebase. `C++` `ESP32`
- **Basic Shell** · A command shell with its own window, built-in commands and command history. `Python` `Tkinter`
- **TCP Chat** · A multi-client chat with a threaded server and a desktop client. `Python` `Sockets`
- **File Sharing Database** · A relational design for a device-to-device file sharing service, from requirements to schema. `MySQL`

## Tools

| Area | Tools |
| :-- | :-- |
| **Languages** | Python, Dart, JavaScript, C#, C++, SQL |
| **AI** | PyTorch, Transformers, TensorFlow, scikit-learn, OpenCV |
| **Apps and games** | Flutter, Unity, Blender |
| **Backend and data** | FastAPI, Node.js, MongoDB, MySQL, SQLite, Firebase |
| **Cloud and testing** | Modal, Kaggle, Selenium, Postman, Git |

<details>
<summary><b>نبذة بالعربي</b></summary>

<div dir="rtl">

وسام الدين أنس عبيد، طالب سنة رابعة في علوم الحاسوب بجامعة السويدي للتكنولوجيا، وتركيزي على الذكاء الاصطناعي. أعمل مع فريق على MedVision AI، منصة تكتب مسودة تقرير صورة الصدر الشعاعية ليراجعها الطبيب. وأبني أيضاً تطبيقات الموبايل بـ Flutter، والخوادم بـ Node.js وFastAPI، والألعاب بـ Unity، والأنظمة المدمجة بـ ESP32.

</div>
</details>

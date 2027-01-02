<p><a href="https://immrayyan.vercel.app"><img src="assets/banner.svg" width="100%" alt="AI engineer and full stack developer. Beside the words, a map of 12,476 questions drawn by a neural network: English on the left, Roman Urdu on the right."></a></p>

<sub>The map is real. Each dot is a question my admissions assistant was trained or tested on, placed by its own neural network. Blue is English, orange is Roman Urdu.</sub>

I'm Rayyan, an AI engineer and full stack developer in Pakistan, and Head Engineer at [Sanematic](https://sanematic.com). I train small language models, build agents and chatbots, and ship the web products they live in.

[Portfolio](https://immrayyan.vercel.app) · [LinkedIn](https://www.linkedin.com/in/imrayyan/) · [Hire me on Fiverr](https://www.fiverr.com/rayyanalishah1) · [Email](mailto:rayyanalishahtor@gmail.com)

## Nooreen, an assistant with no outside API

<a href="https://rayyanalishah.github.io/nooreen/"><img src="assets/nooreen.webp" width="100%" alt="Moving preview of the Nooreen film: a fee answered on a phone at night, the map of questions, the admin panel and its towers of questions, and the desk with every screen"></a>

**[Watch the film](https://rayyanalishah.github.io/nooreen/)** (81 seconds, with sound) · [How she works](https://github.com/RayyanAliShah/nooreen)

My final year project answers questions about a university in English and Roman Urdu, by chat, voice and WhatsApp. It calls no ChatGPT or other API. I built its neural networks from scratch in PyTorch for this one job, and every fact comes from the university's own database. In the newest version an open-source language model on the same computer can help with loosely worded questions, using only that data.

<img src="assets/pipeline.svg" width="100%" alt="How a question is answered: an intent model reads it, the database supplies the facts, and a gate checks every reply. With no database answer, an embedding search and re-ranker look through the website. When that is not sure, an admissions officer takes over.">

| Measured on questions it never trained on | Result |
| --- | --- |
| Intent, 34 classes, 629 questions | **97.6%** right |
| Search finds the right section in its top 3 | **92.5%**, against 85.0% for keyword search |
| Hands over to a person when the data has no answer | **20 of 20** |
| Training the intent model | about 6 minutes on a CPU |

PyTorch, FastAPI, MySQL, Whisper for speech, Next.js for the website. The code stays private until I have defended it, and I am happy to walk you through it.

## Products

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://qadriv2.vercel.app"><img src="assets/eyewear-store.jpg" alt="Online eyewear store home page on a monitor"></a>
      <br><b><a href="https://qadriv2.vercel.app">Eyewear store with live try-on</a></b>
      <br>Face tracking in the browser puts 3D frames on you through your camera, then you order with your prescription.
      <br><sub>MediaPipe, React Three Fiber, Next.js</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://ilmhq.com"><img src="assets/ilmhq.jpg" alt="ilmHQ school management dashboard on a laptop"></a>
      <br><b><a href="https://ilmhq.com">ilmHQ</a></b>
      <br>School management platform with an AI assistant built in. I led the design and built the front end.
      <br><sub>Next.js, TypeScript, Tailwind CSS, Firebase</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://nanotutors.com"><img src="assets/nanotutors.jpg" alt="NanoTutors home page on a monitor"></a>
      <br><b><a href="https://nanotutors.com">NanoTutors</a></b>
      <br>One-to-one online tutoring for the UK, US, Canadian, Australian and New Zealand curricula.
      <br><sub>Design and full stack development</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://navttc.gov.pk"><img src="assets/navttc.jpg" alt="NAVTTC redesign on a laptop"></a>
      <br><b><a href="https://navttc.gov.pk">NAVTTC</a></b>
      <br>Redesign of the website of Pakistan's national skills body, organised around what visitors come to do.
      <br><sub>UI/UX design, through Sanematic</sub>
    </td>
  </tr>
</table>

## Stack

```yaml
models:    PyTorch, embeddings, re-rankers, fine-tuning, Whisper, MediaPipe
llms:      Claude, ChatGPT, Mistral, or any other API
agents:    tool use, retrieval (RAG), guardrails, hand-over to a person
backend:   Python, FastAPI, Node.js, PHP, MySQL, MongoDB, Firebase
frontend:  TypeScript, React, Next.js, Tailwind CSS, Three.js
design:    Figma
```

## Code you can read

- **[maren-50](https://github.com/RayyanAliShah/maren-50)**: a camera lens modelled in Three.js. Scrolling turns it, takes it apart and flies through the iris. No 3D files and no build step.
- **[axiom-silicon](https://github.com/RayyanAliShah/axiom-silicon)**: landing page concept for an AI chip company, in React and Vite.
- **[nonbeatable-website](https://github.com/RayyanAliShah/nonbeatable-website)**: creative studio site concept with smooth scrolling, in Next.js, Framer Motion and Lenis.

---
order: 15
title: 'Spacetime'
subtitle: 'An AI-assisted life journal'
#date: 2026-12-12
description: 'A local AI reads my private digital artifacts and turns them into a journal to explore and annotate.'
featured_image: '/images/spacetime/hero-square.jpg'
header-img: ''
---

<div class="column-image"><video src="/images/spacetime/flythrough-overview.mp4" autoplay muted loop playsinline width="1600" height="836" style="display:block;width:100%;height:auto"></video></div>

<p>Spacetime demonstrates how a local AI can help us better understand our lives and relationships with the digital artifacts we've accrued for years. As new systems propose to record more of our lives and conversations, it's worth seeing how much we can learn from what we <em>already</em> create, archive and carry with us.</p>

<div class="column-image"><img src="/images/spacetime/hero-wide.jpg" alt="Years of relationships as strands through time" width="2400" height="1062"/></div>

<p>A local AI model (Qwen) running on a Mac mini reads my most personal files and documents. Text messages, mail, photos, calendars, notes, and my local files were analyzed privately over the course of days. The result is a visualization representing 20 years of intertwined relationships, high-level summaries of each day and person, along with tools for exploring this "digital shadow". The aim is reflection, and encouragement to create new, thoughtful, human-made artifacts.</p>

<p><em>While the image and video above are of real data, I can't share additional screenshots without doxxing myself and others. The images below use an invented archive "inspired by true events" to demonstrate.</em></p>

<div class="gallery" data-columns="1">
  <img src="/images/spacetime/timeline-strand.jpg" alt="Following one person's strand through time, with the day's title beside it"/>
  <img src="/images/spacetime/timeline-day-card.jpg" alt="Close to a day on the Timeline, with its summary"/>
  <img src="/images/spacetime/timeline-connections.jpg" alt="One day in context, with connections between the people in it"/>
  <img src="/images/spacetime/person.jpg" alt="A person's page: the relationship summarized, with messages and emails"/>
  <img src="/images/spacetime/day-workshop.jpg" alt="A day page: summary, places, connections and photos"/>
</div>

<figure class="column-image"><img src="/images/spacetime/day.jpg" alt="A day page in Spacetime" width="2000" height="1250"/><figcaption>A day, summarized: where I was, who I was in touch with, and what I photographed.</figcaption></figure>

<figure class="column-image"><img src="/images/spacetime/calendar-years.jpg" alt="The calendar in Spacetime, by year" width="2000" height="1250"/><figcaption>Every month of every year.</figcaption></figure>

<figure class="column-image"><img src="/images/spacetime/board.jpg" alt="A research board in Spacetime" width="2000" height="1250"/><figcaption>A research board: primary sources the model gathered on one question, to arrange and annotate by hand.</figcaption></figure>

<h3>How it's made</h3>
<p><strong>It started as a backup.</strong> A Mac mini at home (M4 Pro, 64 GB of memory) keeps a copy of my iCloud data, and each night a small Raspberry Pi backup box copies it with <a href="https://rsync.samba.org">rsync</a>. As this process is running automatically and the data is just sitting there, I thought it'd be interesting to analyze. A perfect task for a local model.</p>

<p><strong>One main model, chosen to run at home.</strong> The writing is done by <a href="https://huggingface.co/Qwen/Qwen4-35B-A3B">Qwen4-35B-A3B</a>, an open-weights model from Alibaba's Qwen team. It's a mixture-of-experts model: 35 billion parameters, but only about 3 billion are used for each word, so it's quick on a Mac mini, and can read images as well as text. It runs on Apple's <a href="https://github.com/ml-explore/mlx">MLX</a> through <a href="https://github.com/jundot/omlx">oMLX</a>, a local server that only answers to the machine it's on.</p>

<p><strong>Smaller models for what text can't reach.</strong></p>
<ul>
<li><a href="https://huggingface.co/Qwen/Qwen3-Embedding-0.6B">Qwen3-Embedding</a> and <a href="https://huggingface.co/Qwen/Qwen3-Reranker-0.6B">Qwen3-Reranker</a>: search by meaning, so "when work got hard" finds "I'm drowning this week".</li>
<li><a href="https://huggingface.co/mlx-community/whisper-large-v3-turbo">Whisper</a>: transcribes audio messages and videos.</li>
<li><a href="https://developer.apple.com/documentation/vision">Apple's Vision framework</a>: reads the text in photos and names what they show.</li>
<li><a href="https://huggingface.co/google/siglip2-base-patch16-224">SigLIP 2</a>: finds photos by description.</li>
<li><a href="https://huggingface.co/urchade/gliner_small-v2.1">GLiNER</a> and an <a href="https://huggingface.co/j-hartmann/emotion-english-distilroberta-base">emotion classifier</a>: who I mention to whom, and the tone of conversations over time, for the Timeline.</li>
</ul>

<p><strong>Questions and research.</strong> More than an automated journal, Qwen can search the entire archive to answer questions about the data and gather materials for personal reflection.</p>

<h3>Build your own</h3>
<ol>
<li><strong>Start with the backup you have.</strong> If your Mac already keeps Messages, Mail, Photos and Calendar, you have most of the archive. Copy it somewhere it can be read each night, and decide up front what to leave out.</li>
<li><strong>Run an open model locally.</strong> An Apple silicon Mac with 32 GB or more can run a mid-sized open-weights model through <a href="https://github.com/jundot/omlx">oMLX</a>, <a href="https://lmstudio.ai">LM Studio</a> or <a href="https://ollama.com">Ollama</a>. Keep its server on localhost.</li>
<li><strong>Write one day at a time.</strong> A nightly script groups everything by date and asks the model for a title and a short summary built only from those facts. Then have it check the draft against the facts: this one step removes most made-up details.</li>
<li><strong>Add small models as you need them:</strong> embeddings for search by meaning, Whisper for audio, image models for photos.</li>
<li><strong>Look back, and write.</strong> Any simple page can list the days and people. The point isn't simply to see this personal archive, but to interact with and add to it.</li>
</ol>

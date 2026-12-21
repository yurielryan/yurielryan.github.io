---
layout: archive
title: ""
permalink: /research/
author_profile: true
toc: true
---

{% include base_path %}

# Motivations
<!-- My research is driven by the goal of **Collaborative AI** --- a deliberate push to have humans and AI continuously augment each other in a positive feedback loop. To establish this, I believe that artificial intelligence should be able to **continuously adapt or evolve** to humans or to the problem at hand. This means possessing qualities that go beyond rote learning (e.g., social intelligence or autonomy to propose tasks to learn on its own).

Current models exhibit an "intelligence" that appears to meet these needs, but this capability often stems from [scaling compute, data, and parameters](https://openai.com/index/scaling-laws-for-neural-language-models/). This approach is not only inefficient (relative to how humans learn), but also promotes a black-box paradigm that discourages scientific methods. For these reasons, I try to move beyond simply scaling anything and everything, and work towards a more principled understanding of how concepts --- and by extension, intelligence --- emerge; this usually involves adapting a theoretical framework and/or tuning one "knob" while holding others constant to isolate specific causes and effects.

I also think this human-AI symbiosis could manifest as a form of **Collective Intelligence**: humans and agents (or even between clusters of each side) exchanging what they know for the collective to benefit. To this end, I am looking to work on self/co-evolving agents (as a prospective PhD student) through the different lenses of **Information Theory**. For example, this could involve modelling a multi-agent system as communication channels (e.g., how much of the task-relevant signal is preserved/faithful when information flows from one agent to another) or considering what is accessible or useful information to an agent (e.g., V-Information or PID).

--> 

I am trying to better understand how information can become useful for learning. This curiosity stem from my first work in multimodal humor. I'm fascinated by the idea that some information (e.g., sarcasm, humor) is emergent, requiring a synergistic effect between multiple sources. This led me down the rabbit hole of information theory and using frameworks from this field to quantify task-relevant signals.

<figure markdown="1">

![Overview diagram titled "What information is useful for learning?".](/images/sop_figure_v2.svg)

<figcaption markdown="span">This figure outlines what I understand about self-improving agents, and how information theory can be useful --- in addressing the open problems --- for learning (eliciting and teaching new capabilities) in this setting.</figcaption>
</figure>

# Current Works
**[Ongoing]** Choosing whether to self-improve through the harness or the weights. I'm looking at how MDL could be used to select the optimal self-learning method for various tasks. This would be relevant to practioners and future directions in generalization for these self-improving systems.

**[Ongoing]** Self-improving agents for social behavior. I'm thinking about how we can produce more reliable learning signals for RL on less verifiable tasks. This would be relevant to problems in social intelligence, modelling styles, preferences etc.


<!-- My [latest work](https://icml.cc/virtual/2026/poster/61360) utilizes the Partial Information Decomposition (PID) framework to analyze multimodal data. This allows me to derive insights from how modalities interact --- redundant interactions (overlapping information), unique interactions (exclusive information), synergistic interactions (emergent information) --- to produce task-relevant information. I then operationalize these insights to systematically tune these interactions in instruction datasets. In doing so, I showed that carefully increasing redundant interactions could train vision language models that are more robust to hallucinations and ambiguous modalities. -->


# Longer-term Interests

As an extension of my motivations (see above), I am quite curious on how agents can use existing information to derive and validate new conclusions. More fundamentally, I hope to work towards this direction: 

> How can we measure whether an agent has created new information (knowledge) or acquired new capabilities relative to itself?
{: .rq}

<!-- Building on the insights from my current work at NUS, I would utilize prequential MDL to characterize when improvements reflect elicitation or acquisition of new capabilities (Donoway et al., [2025] (https://papers.nips.cc/paper_files/paper/2025/hash/dd16e008534dc52fab72fdedad069d5c-Abstract-Conference.html), [2026](https://proceedings.mlr.press/v306/donoway26a.html)) -->

During my PhD, I hope to see my work as a series of projects under this long-term interest.

# Selected Publications

{% if site.author.googlescholar %}
You can also find the updated articles on [my Google Scholar]({{ site.author.googlescholar }}).
{% endif %}

<!-- New style rendering if publication categories are defined -->
{% if site.publication_category %}
  {% for category in site.publication_category  %}
    {% assign title_shown = false %}
    {% for post in site.publications reversed %}
      {% if post.category != category[0] %}
        {% continue %}
      {% endif %}
      {% unless title_shown %}
##      {{ category[1].title }}
        {% assign title_shown = true %}
      {% endunless %}
      {% include archive-single-publication.html %}
    {% endfor %}
  {% endfor %}
{% else %}
  {% for post in site.publications reversed %}
    {% include archive-single-publication.html %}
  {% endfor %}
{% endif %}

{% include copy-bibtex.html %}

# Intrigued but Unavailable
I'm intrigued by the potential of AI and the impact it can have in a variety of topics. Below is a list of projects that I had thought about exploring, but I'm currently unable to due to existing commitments. These projects are my "hear me out" ideas. If you are interested in collaborating for any of these, please do reach out :)

**Modelling social communication as a lossy channel.** Social intelligence is challenging because "decoding" the true state from observations can be very lossy/noisy (e.g., misunderstanding the intent, ambiguous information). I was thinking along ideas of modelling agent to agent communication (including latent space) as a lossy channel.  

![Diagram of social inference as a lossy channel: a sad person (internal state Z) shows a smiling face ("I'm fine", observed behavior X), and a perceiver decodes the observed state as Z-hat, incorrectly reading them as fine.](/images/lossy_humans.jpg)


**Supervised Yearning: Learning the language of Love.**
Beyond the "5 love languages" (acts of service, quality time, gifts, touch, and affirmation) that naturally involve multiple modalities, I'm intrigued by the interplay of culture and romance. In particular,

- Can models learn "love languages" and adapt that knowledge to different cultures (East vs West)?
- Can we quantify romance? What makes a love letter romantic?
- Can a model, trained on being an expert in romance, counter love scams: a type of scam that is not only <a href="https://www.dbs.com/livemore/money/types-of-scams-singapore.html" target="_blank">common</a> in Singapore, but also painful financially and emotionally?

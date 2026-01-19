### Interview

Adam Marblestone - CEO of [Convergent Research](https://www.convergentresearch.org/). Also on the board of [Lean Programming Language](https://lean-lang.org/) ... (for formal proofs)

OMG they are *so* close to the stuff in this project. Good news/bad news: Good - at least we are thinking in the right space. Bad: They have so much resource. Q. How to compete? A. By attracting a community.

Marblestone's utterances are amazingly precise. With most speakers you have to untangle speech to get decent statements on paper, but with Marblestone you get intelligence directly from mouth to page. Ugh! Dude is smart.

* Interview on YouTube [here](https://youtu.be/_9V_Hbe-N1A?si=R0e4NRXU8R-dbNhU)

### Timestamped notes

* 8:00 Marblestone uses a prestige-and-shame example with a hypothetical misrepresentation of Yann LeCun's work
* 8:25 If we're going to be able to seek status in the tribe, or learn from knowledgeable people ... or *exchange knowledge and skills with friends but not with enemies* (@joerasmussen's emphasis)
* 19:30 Dwarkesh breaks out of interview format to essentially run an advertisement for Gemini, but the example he uses is multi-agent learning. In the language of this project, he makes a village of 16 agents to play against each other. Each has 1/16th of the compute , but the best performance amongst the villagers shows signs of outperforming a separate run with a single agent playing itself with the full hit of 16/16ths of the compute
* 27:25 Marblestone citing Steve Byrnes about what is learned in the genome versus what is learned culturally; and specifically linking this to the dynamism of our evolutionary environments ... @joerasmusen: We are the learning ape. Our relatives are all stuck in single, very specific environments
* 30.20 Marblestone cites the neuroscience BRAIN project mapping to create 'Single Cell Atlases'. He talking about a diversity of different weird cell types, seemingly for the deep, hard-wired stuff, compared with the relatively homogeneous processors (like banks of GPU!!) for learning ... and again more pithily ...
* 31:20 Marblestone: "There are a lot more weird and diverse and bespoke cell types in the steering subsystem, basically, than there are in the learning subsystem

### Observation:
At this point, Marblestone is making me think: 

Up to now I've had in my mind a model of (1) processors, (2) connections, and (3) connection weights. 

But now I'm going for (1) processors, (2) connections, (3) weights, **AND (4) how *frozen* the weights are** ... 

... in this scheme, ancient, basically hardwired connections would be *way frozen* whereas the learning circuitry is much more plastic. 

I know I'm always in danger of over-thinking by analogy, but the analogy that hits me as you go through these levels is that it feels like taking successive derivatives. In the sense that each time you throw away a bunch of specifics in order to reveal a deeper pattern.
Which would beg the question ... what are the *next* derivatives after *degrees-of-frozenness*?

Also all that frozen stuff seems to be the first filters - fast, non-negotiable reflex responses that close down the set of possibilities to a large degree before they are submitted to more 'learning-y' plastic-y circuitry. It's not in this interview, but I've heard elsewhere the idea that a lot of behaviour is instinctive, and then the more conscious, slower, learning-y circuitry makes a justification of behaviour *after the event*. Kinda like, "Yes, that was me, I'm prepared to own that." Or even something like, "Yes, I *am* me." And the distress of people who have dissociation and voice their complaint as, "Unfortunately I am not me .. and it hurts."  

### Return to notes

* 34:10 The load in the genome of storing the information to wire-up all the 'weird' cell types in the steering subsystem of the brain. This stuff is expensive!
* 38:00 Preconditions of the development of language
* 40:00 Marblestone cites Max Bennett, *A Brief History of Intelligence*
* 46:40 Marblestone, " Conditional on my having a high reward ... sample a plan that I would have had to get there. That's inference of the plan part from the reward part. I'm clamping the reward as high and inferring the plan ..."
* 48:00 Dwarkesh cites Joseph Henrich about cultural knowledge. He stumbles over two examples that I am also reading from Henrich's book, *The Secret of our Success* (1) How to prepare a bean that takes ten steps of processing in order not to be poisonous (2) How to hunt a seal at a beathing hole in the arctic. "There's no way but tyring shit over generations ... and it strikes me tha this is just model-free RL happening at a civilizational level." Marblestone comes back with, "Evolution is the simplest algorithm in some sense, right? And if we believe that all of this can come from evolution, the outer loop can be extremely <ins>not</ins> foresighted ... and so what does that tell you? ... Maybe that simple algorithms can just get you anything if you do it enough."
* 52:00 Energy budgets. Low voltage, slow switches in the brain. Co-location of memory and compute
* 58:10 Citing Steve Byrnes again, "He's very concerned that the minimum viable things in the steering subsystem that you need to get something smart is way less than the minimum viable set of things you need for it to have human-like social instincts and ethics." IE the bugger is dangerous because it might get smart *before* it gets nice. This project is exploring the opposite possibility: that the only damn way it's going to get smart is by being nice
* 1:06:00 Marblestone starts unconsciously moving his wedding ring from one finger to another. hehehe brains on display! cf that other guy Dwarkesh interviewed, who started unconsciously making a curl with his hair and sticking it in his ear? Who was that?  ... (It was in the [Dario Amodei interview](https://www.youtube.com/watch?v=Nlkk3glap_U) !! Damn crazy smart people.)
* 1:23:30 ... perhaps not directly relevant to the project, (but holy crap!) ... a conversation about 'automating math'. The Lean programming language can verify proofs. Marbles stone believes it is not too far away to have functionality that looks through the network of proofs to search for 'good' theorems ... being those theorems that compress the existing bod of proofs ... for example if there are 50 proofs that are all long and cumbersome, but then the AI finds and proves a simple little theorem that compresses those 50 proofs into much smaller statements (or perhaps demonstrates that 40 of them are just special cases of the remaining 10) ... than that would be a good proof. And the mathematicians are redundant, far out!! ... get a trade as a sparky or a plumber, dude, at least you'll be quick to calculate how much cable or pipe you can save by cutting the corner :p 
  * Ie use something recognisably similar to AlphaGo, but instead of playing Go for reward, the thing is playing the mathematics game with the Riemann hypothesis as a reward
  * 1:28:50 ... also to apply such a 'formal proof' approach to demonstrate that a given piece of software is not hackable by these sets of attack vectors. I saw examples of this at IETF Montreal
* From 1:44:55 The [Gap Map](https://www.gap-map.org/) - a list of 'gaps' identified by researchers. Things that, if solved or built or invested in ... could lift a whole discipline together
  * Far out, the **Gap Map** is great. Out of 104 gaps identified, our project has something to say about half-a-dozen or so:
    * [AI could go rogue](https://www.gap-map.org/gaps/ai-could-go-rogue/)
    * [AI could be misused](https://www.gap-map.org/gaps/ai-could-be-misused/)
    * [AI is still narrow in its reasoning and planning](https://www.gap-map.org/gaps/ai-is-still-narrow-in-its-reasoning-and-planning/)
    * [Biological life is our only working example of complex evolved computation](https://www.gap-map.org/gaps/biological-life-is-our-only-working-example-of-complex-evolved-computation/) ... for starters, I straight-up disagree with the premise. We are *so* resistant to understanding the evolution of memes as life ... but maybe it would be rather simpler to make the argument that memes are a *working example of complex evolved computation*
    * [Limited tools for improving individual, social, and societal epistemics in the face of misinformation](https://www.gap-map.org/gaps/limited-tools-for-improving-individual-social-and-societal-epistemics-in-the-face-of-misinformation/)
    * [Labor-replacing AI could lead to human disempowerment](https://www.gap-map.org/gaps/labor-replacing-ai-could-lead-to-human-disempowerment/)
    * [Our platforms for civic engagement and democratic decision making don't take advantage of 21st century scalable technology](https://www.gap-map.org/gaps/our-platforms-for-civic-engagement-and-democratic-decision-making-dont-take-advantage-of-21st-century-scalable-technology/)
    * ... and the *Links* project is more distantly related to the gaps that are about coordinated action - which is essentially all of them



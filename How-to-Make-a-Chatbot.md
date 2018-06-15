A chatbot is a type of computer program whose purpose is to converse with people through a text or voice-based user interface. The idea that a machine could mimic human behavior in a conversation was first described by Alan Turing in 1950, [Computing Machinery and Intelligence](https://www.csee.umbc.edu/courses/471/papers/turing.pdf). Later in the 1960s, Joseph Weizenbaum created a piece of software called ELIZA, the precursor to modern chatbot programs. Today, chatbots are widely used in areas such as e-commerce, customer support, advertising, and video-games.

The principle behind how a chatbot works is fairly straightforward: it scans user input for specific patterns, matches them with entries in its database, and then provides the appropriate output. Depending on the complexity of the bot, the patterns can be single words, phrases, sentences, or entire blocks of text. In terms of output, more complex bots can formulate sentences that resemble human speech in real-time, through a process called natural language generation.
In general, chatbots can be developed in one of two ways, depending on your technical proficiency. One is to code everything from scratch, possibly using a third-party bot development framework. The other is to use a bot creation platform, which limits the scope of what you can make, but makes the process easier for laymen. The exact implementation varies between the two, but the underlying logic is the same as what we've described above.

## Preliminary Data Analysis

Chatbot software is made with a specific goal in mind. For example, the purpose of a customer support chatbot is to answer common queries concerning a product or service. In order to perform this role with a reasonable degree of success, the bot has to understand what the user is asking for on some level. To do this, a chatbot will analyze user input in terms of [intents and entities](https://medium.com/@brijrajsingh/chat-bots-designing-intents-and-entities-for-your-nlp-models-35c385b7730d).

An intent is simply what the user hopes to accomplish by interacting with a chatbot, i.e. to find a solution for a problem he is having. Different user input sentences can express the same underlying intent, so a chatbot has to be trained to correctly identify intents when expressed in natural language. A subset of this process involves identifying entities within a sentence. Entities are specific keywords that make the process of identifying user intent easier. An example would be a phrase such as "card declined", which would tell the chatbot that the user has an issue with one of the payment options.

Information derived from analyzing intents and entities is used to create a database which the chatbot will use to parse user input. This database then has to be paired up with another one which contains information the user is looking for, such as instructions on how to solve a particular problem they are having.

## Conversation Logic Design

What makes chatbots different from information retrieval tools such as search engines, is a more natural, conversation-like user experience. A chatbot has the ability to maintain a flow of conversation while simultaneously executing complex algorithms under the hood. A part of these algorithms is specifically tasked with making the interaction between the chatbot and user feel more like a dialogue.

Simple chatbots use the model of a dialogue-tree to simulate the flow of conversation. A dialogue-tree is simply a network of nodes, which are traversed in sequence to create the sense of back-and-forth conversation. The chatbot chooses which thread to follow along the tree in accordance with user input, specifically on the basis of intents and entities it can identify within the user's sentences. More complex chatbots tend to have a more nonlinear structure underpinning their interactions with the user, and the most advanced ones use A.I. algorithms to dynamically generate the best possible answer to the user's query.

The complexity of the underlying logic will determine whether your chatbot sounds like it is reading from a script, or talking naturally. Neither of the two options is inherently worse – in some instance a more conversational tone is the optimal solution, whereas in others sounding more formal is the best way to go.

## Development Tools

With regards to the technical aspects of chatbot creation, there are two approaches that you can take. One option is to code a chatbot from scratch within a bot development framework, and the other is to assemble it from pre-existing modules by using a bot creation platform. Both approaches are equally viable, depending on what kind of bot you are making, which communication channel you plan on using, and your technical competency. 

Writing your own chatbot code gives you the freedom to have it behave exactly as you want, provided you have adequate technical knowledge. Python is the usual programming language of choice for chatbot creation, in part due to its popularity in related fields such as data science and machine learning.

An alternative to writing your own chatbot is to use chatbot creation platform. These services come with a GUI that enables laymen to assemble a chatbot without going into the technical details of how it is implemented.
You can also turn to companies like [Servisbot](https://servisbot.com/), who can create a chatbot for you, and help you set it up the way you prefer. 

## Conclusion

As the knowledge and tools for their creation are becoming more widely available, chatbots are seeing more and more use across the industry. A simple chatbot for improving customer engagement can be assembled in a day with little effort, and bot frameworks have significantly reduced development time for more sophisticated chatbots. If you have ever thought about adopting chatbot tech for private, as well as commercial purposes, now would be the perfect time to try it out.

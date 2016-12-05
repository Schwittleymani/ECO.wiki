* for some frontend, where we help, filter, training output:
add multiple choice part for a variety of answers. creating generative approach with us selecting direction

* for longer user input try to imitate grammatical structure of input sentence. imitation makes you like things

* add emotions: http://willowtreeapps.com/blog/part-1-shortcuts-to-chatbot-emotional-intelligence/ ?

* search for interviews on the web / ( or better youtube since its more conversational there, get their captions...) and make a use of q & a patterns 

* scrape or download IRC conversation logs for getting answers to a question. actually its not really questions and not really answers. its just the next step in a conversation that needs to be generated..

* twitter / facebook bot https://pypi.python.org/pypi/fbchat/ & https://github.com/bear/python-twitter
Maybe even the newly available fb messenger platform for chat bots: https://developers.facebook.com/products/messenger/

* checkout ross goodwin's stuff: https://github.com/rossgoodwin?tab=repositories
e.g. https://github.com/NaNoGenMo/2016/issues/122

* use rasa or some cloud api to generate entities for inputs (place, time, persons, ...)
 * http://blog.mashape.com/list-of-25-natural-language-processing-apis/
 * https://cloud.google.com/natural-language/
 * https://dandelion.eu/semantic-text/entity-extraction-demo/

* use text classification in order to find out the topic of what is being typed in (tutorial for 20 newsgroup data classification: http://scikit-learn.org/stable/tutorial/text_analytics/working_with_text_data.html )

* how move from one model to another. if word1(w1) is not found in a model1(m1), search it in another m2. if its found else 
 check which similar words of w1 in m2 are found in m1. add virtual vector based on the distance relations of similar words found in both models
 * if word isn't found in any model search on the web and learn something about the word...

* build some kind of doc2vec & word2vec combination arithmetik
 * e.g. vec('I like turtles') + vec('art') = 'I like turtles painted by Claude Monet.'

* during the installation, have a real person answer as well.

* checkout ross rossgoodwin's stuff https://github.com/rossgoodwin?tab=repositories e.g. https://github.com/NaNoGenMo/2016/issues/122
... and https://github.com/NaNoGenMo/2016/issues

* far out, more like an inspiration
... GAN for text. constant search, or try to stitch together with tensorflow
discriminator come from real text, or only real grammar: http://www.iangoodfellow.com/slides/2016-12-04-NIPS.pdf

* learn from other chatbots..
 dafür gibt schon ein issue oder?
 unsere chatbots in die welt lassen.. random mit menschen, anderen bots chatten lassen...
 * http://mashable.com/2016/12/05/microsoft-new-chatbot-zo/?utm_cid=mash-com-Tw-tech-link%23sd613jsnjlqd#bQUakmlaX5q8

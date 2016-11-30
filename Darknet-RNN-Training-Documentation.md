I trained a RNN with [darknet](https://github.com/pjreddie/darknet) on data/eco/NAIL_DATAFIELD_txt/parsed_mixed_languages/**arts_arthistory_aesthetics.txt**

    cd /home/marcel/devel/darknet
    ./darknet rnn train cfg/rnn.train.cfg -file ~/drive/data/eco/NAIL_DATAFIELD_txt/arts_arthistory_aesthetics.txt

Samples after training process of 50% (loss of 0.45)

* temperature 1.0: https://gist.github.com/mrzl/caa152197414780a31129678ebd29deb
* temperature 0.7: https://gist.github.com/mrzl/9d7c46a8d29ba886ad8c3d681a8092ea
* temperature 0.5: https://gist.github.com/mrzl/319931df2613b19acbb36bde97cfc939
* temperature 0.3: https://gist.github.com/mrzl/350ad7c7fbe07daf1363f018f06210a0
* temperature 0.1: https://gist.github.com/mrzl/627c794bd6e879ead046433893100d92

Samples after finished training (loss of 0.43)

* temperature 1.0: https://gist.github.com/mrzl/b4ade1037cefde16de5e757c71302e00
* temperature 0.7: https://gist.github.com/mrzl/38490347cb69b8ff1bccb40a2504be28
* temperature 0.5: https://gist.github.com/mrzl/9818341e20ed3095a375ad173f42af2f
* temperature 0.3: https://gist.github.com/mrzl/48f2270d1e31fb854b2bf63fc725ef4e
* temperature 0.1: https://gist.github.com/mrzl/3b972f2c77d84a402a00997be7d9ebe6

It would be interesting to repeat this when the training text only contains english. TBC
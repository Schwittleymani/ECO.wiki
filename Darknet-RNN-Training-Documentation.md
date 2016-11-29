trained a RNN with darknet for 50% of the progress (thats when a checkpoint to sample is created):

    cd /home/marcel/devel/darknet
    ./darknet rnn train cfg/rnn.train.cfg -file ~/drive/data/eco/NAIL_DATAFIELD_txt/arts_arthistory_aesthetics.txt

data/eco/NAIL_DATAFIELD_txt/arts_arthistory_aesthetics.txt contains

    1627 pdf's
    1043153 extracted, proper lines of text (only 27% used of overall txts, see statistic below)
    resulting in 132MB plain text usable for training

![](https://github.com/mrzl/ECO/blob/master/data/images/art_arthistory_aesthetics_statistic.jpg)

i did some test samples with different temperatures:

* temperature 1.0: https://gist.github.com/mrzl/caa152197414780a31129678ebd29deb
* temperature 0.7: https://gist.github.com/mrzl/9d7c46a8d29ba886ad8c3d681a8092ea
* temperature 0.5: https://gist.github.com/mrzl/319931df2613b19acbb36bde97cfc939
* temperature 0.3: https://gist.github.com/mrzl/350ad7c7fbe07daf1363f018f06210a0
* temperature 0.1: https://gist.github.com/mrzl/627c794bd6e879ead046433893100d92
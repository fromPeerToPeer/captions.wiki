As a technical reviewer, your job is to proof-read the captions for our videos. That means watching the video with captions enabled, and correcting any mistakes that you notice. The captions are provided as a SubRipText (.srt) file, which is a plain text format. You can make corrections using your choice of text editor.

You will be assigned a 15-30 minute portion of video to review. We get full coverage by assigning different portions of video to other technical reviewers. If the video runs for 90 minutes and we get six volunteer technical reviewers, each person will be assigned a 15 minute portion. Whereas if we get three volunteers, each person will be assigned a 30 minute portion of video to review.

## Get ready to review

Before you begin reviewing captions you'll have to:

* download the video (you should receive a link in an email from SendOwl)
* create your own fork of the captions repository and clone it locally
* install the VLC media player
* open the video and `.srt` files using VLC media player

When you've done all of that, you're ready to start proof-reading captions.

## Meet the SubRip text format

Here's a snippet from an `.srt` file:

    1
    00:00:01,450 --> 00:00:02,810
    Welcome to Peer to Peer

    2
    00:00:02,820 --> 00:00:05,650
    where you can watch our
    experts solve tech problems.

Each caption is made up of 3 things:

* the caption number
* the timestamps, marking the start and end times for each caption
* the caption text

As a technical reviewer, we ask that you pay attention only to the caption text. Our transcriptionist is responsible for getting the timings right.

## Submit your changes as a pull request

When you've finished reviewing the portion of video you were assigned, you can submit your changes as a [pull request](https://help.github.com/articles/using-pull-requests/).
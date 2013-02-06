Images are served through our images API.

## Parameters

pixels max height for thumbnail

    h=<pixels>

max width for thumbnail

    w=<pixels>

allow cropping thumbnail. Use with the h & w options to get an exact size.

    c=1

## Examples

Full-size image:

    http://images.goldstar.com/gse_media/109/6/journeyuterus-072409.jpg

Fixed width image (height varies):

    http://images.goldstar.com/gse_media/109/6/journeyuterus-072409.jpg?w=200

Fixed height image (width varies):

    http://images.goldstar.com/gse_media/109/6/journeyuterus-072409.jpg?h=200

Max size (width or height will vary):

    http://images.goldstar.com/gse_media/109/6/journeyuterus-072409.jpg?h=200&w=100

Fix sized (turn on cropping):

    http://images.goldstar.com/gse_media/109/6/journeyuterus-072409.jpg?h=200&w=100&c=1
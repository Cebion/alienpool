SUBDIRS = sprites sounds

EXTRA_DIST = starscape.png VeraBI.ttf mainmenu.png alienpool-48.png \
	     h.png s.png alienpool.xpm

alienpooldir = $(datadir)/games/alienpool
alienpool_DATA = sprites starscape.png mainmenu.png VeraBI.ttf \
	         h.png s.png alienpool.xpm

pixmapdir = $(datadir)/pixmaps
pixmap_DATA = alienpool-48.png alienpool.xpm

uninstall-local:
	rm -rf $(alienpooldir)
	rm $(pixmapdir)/alienpool-48.png
	rm $(pixmapdir)/alienpool.xpm

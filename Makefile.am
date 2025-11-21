SUBDIRS = src data doc

EXTRA_DIST = \
	autogen.sh \
	alienpool.scores \
	TODO

AUTOMAKE_OPTIONS = gnu

install-exec-local:
	$(mkinstalldirs) $(DESTDIR)$(localstatedir)/games/
	test -e $(DESTDIR)$(localstatedir)/games/alienpool.scores \
	|| $(INSTALL_DATA) alienpool.scores \
	$(DESTDIR)$(localstatedir)/games/alienpool.scores

uninstall-local:
	-rm -f $(DESTDIR)$(localstatedir)/games/alienpool.scores

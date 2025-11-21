bin_PROGRAMS = alienpool

alienpool_SOURCES = main.cc \
	            Alien.hh Alien.cc \
	            Bonus.hh Bonus.cc \
	            Bullet.hh Bullet.cc \
                    Ship.hh Ship.cc \
                    SpriteBase.hh SpriteBase.cc \
                    Sprite.hh Sprite.cc \
		    Level.hh \
		    common.hh

AM_CPPFLAGS = -DDATADIR=\"$(datadir)/games/alienpool\" \
	      -DLOCALSTATEDIR=\"$(localstatedir)/games\"

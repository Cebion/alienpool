# -*- Autoconf -*-
# Process this file with autoconf to produce a configure script.

AC_INIT(alienpool, 0.2.0, mike@taequin.org)

AC_CANONICAL_TARGET

AM_INIT_AUTOMAKE(alienpool, 0.2.0)
AC_CONFIG_SRCDIR([src/main.cc])
AM_CONFIG_HEADER(config.h)

# Checks for programs.
AC_PROG_CXX
AC_PROG_CC

# Checks for typedefs, structures, and compiler characteristics.
AC_HEADER_STDBOOL
AC_C_CONST

# Checks for libraries.
AM_PATH_SDL(1.1.4,, AC_MSG_ERROR(SDL >= 1.1.4 is needed))

AC_CHECK_LIB(SDL_image, IMG_Load,,
AC_MSG_ERROR(SDL_image not found))

AC_CHECK_LIB(SDL_ttf, TTF_OpenFont,,
AC_MSG_ERROR(SDL_ttf not found))

AC_CHECK_LIB(SDL_mixer, Mix_OpenAudio,,
AC_MSG_ERROR(SDL_mixer not found))

CXXFLAGS="$CXXFLAGS $SDL_CFLAGS"
LIBS="$LIBS $SDL_LIBS -lSDL_image -lSDL_ttf -lSDL_mixer"

AC_CONFIG_FILES([
Makefile
src/Makefile
data/Makefile
doc/Makefile
data/sounds/Makefile
data/sprites/Makefile
data/sprites/alien/Makefile
data/sprites/alienbullet/Makefile
data/sprites/bullet/Makefile
data/sprites/dumbalien/Makefile
data/sprites/ship/Makefile
data/sprites/thrustship/Makefile
data/sprites/healthbonus/Makefile
data/sprites/shootbonus/Makefile
data/sprites/hyperbonus/Makefile
])

AC_OUTPUT

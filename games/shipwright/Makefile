COMMENT =	game PC port of The Legend of Zelda: Ocarina of Time

V =		9.3.1
PKGNAME =	shipwright-${V}
DIST_TUPLE =	github HarbourMasters Shipwright ${V} .

# install location
INSTALL_PREFIX=	share/shipwright

CATEGORIES =	games emulators

HOMEPAGE =	https://www.shipofharkinian.com/

MAINTAINER =	xxx

# make versions
DR_LIBS_ID=	da35f9d6c7374a95353fd1df1d394d44ab66cf01
GAMECTRLDB_ID=	f510b74438d08d7dd55ed06673f473bd1cc28b85
LIBULTRASHIP_ID=da6daf1a50a5e46d6641408d52227e31e85e46df
TORCH_ID=	2ab12fe9660aec04e02ee89fe81baed304a1a1d6
# libultraship
IMGUI_ID=	v1.91.9b-docking
LIBGFXD_ID=	008f73dca8ebc9151b205959b17773a19c5bd0da
PRISM_ID=	1de054450e7b3c5f777d2e3dfcb228ad120c329d
STB_ID=		0bc88af4de5fb022db643c2d8e549a0927749354
STORMLIB_ID=	v9.25
THREADPOOL_ID=	v4.1.0
MONOCYPHER_ID=	0d85f98c9d9b0227e42cf795cb527dff372b40a4
# Torch
TINYXML2_ID=	10.0.0
YAMLCPP_ID=	yaml-cpp-0.9.0

# Shipwright depends:
# dr_libs, audio decoding libraries for C/C++, each in a single source file, MIT
# SDL_GameControllerDB, mappings to be used with SDL, Zlib licence
# libultraship, reimplementations of libultra (n64 sdk) functions, MIT
# Torch, generic asset processor for games, MIT
DIST_TUPLE+=	github mackron dr_libs ${DR_LIBS_ID} dist/dr_libs
DIST_TUPLE+=	github mdqinc SDL_GameControllerDB ${GAMECTRLDB_ID} \
		dist/SDL_GameControllerDB
DIST_TUPLE+=	github Kenix3 libultraship ${LIBULTRASHIP_ID} libultraship
DIST_TUPLE+=	github HarbourMasters Torch ${TORCH_ID} torch

# libultraship depends:
# imgui, Bloat-free Graphical User interface for C++, MIT
# libgfxd, display list decompiler library, MIT
# prism, preprocessor that uses Prism pseudo language, MIT
# stb, single-file public domain libraries(check stb) for C/C++, MIT
# StormLib, library that can work with Blizzard MPQ archives, MIT
# ThreadPool, thread pool library, MIT
# Monocypher, easy to use, easy to deploy crypto library, BSD-2 & CC-0
DIST_TUPLE+=	github ocornut imgui ${IMGUI_ID} dist/imgui
DIST_TUPLE+=	github glankk libgfxd ${LIBGFXD_ID} dist/libgfxd
DIST_TUPLE+=	github KiritoDv prism-processor ${PRISM_ID} dist/prism
DIST_TUPLE+=	github nothings stb ${STB_ID} dist/stb
DIST_TUPLE+=	github ladislav-zezula StormLib ${STORMLIB_ID} dist/StormLib
DIST_TUPLE+=	github bshoshany thread-pool ${THREADPOOL_ID} dist/ThreadPool
DIST_TUPLE+=	github LoupVaillant Monocypher ${MONOCYPHER_ID} dist/Monocypher

# Torch common depends:
# yaml-cpp, YAML parser and emitter in C++, MIT
# tinyxml2, C++ XML parser easy to integrate, Zlib licence
DIST_TUPLE+=	github jbeder yaml-cpp ${YAMLCPP_ID} dist/yaml-cpp
DIST_TUPLE+=	github leethomason tinyxml2 ${TINYXML2_ID} dist/tinyxml2

PERMIT_PACKAGE =	Contains SGI code with redistribution restrictions

WANTLIB += ${COMPILER_LIBCXX} GL SDL2 SDL2_net bz2 c
WANTLIB += fmt m ogg opus opusfile spdlog vorbis vorbisenc
WANTLIB += vorbisfile z zip

FIX_CRLF_FILES=		ZAPDTR/ZAPD/CMakeLists.txt

# C++20
COMPILER =		base-clang ports-gcc

MODULES =		devel/cmake \
			lang/python

BUILD_DEPENDS =		devel/boost \
			textproc/nlohmann-json
RUN_DEPENDS =		devel/desktop-file-utils
LIB_DEPENDS =		audio/libogg \
			audio/libvorbis \
			audio/opusfile \
			audio/opus \
			archivers/libzip \
			devel/sdl2 \
			devel/sdl2-net \
			devel/spdlog \
			graphics/png \
			textproc/tinyxml2

# upstream default
CONFIGURE_ARGS+=	-DCMAKE_BUILD_TYPE=Release \
			-DBUILD_REMOTE_CONTROL=1 \
# system install
CONFIGURE_ARGS+=	-DNON_PORTABLE=ON \
			-DCMAKE_INSTALL_PREFIX=${LOCALBASE}/${INSTALL_PREFIX}
# OpenBSD specific:
# CMAKE_CXX_COMPILER_CLANG_SCAN_DEPS-NOTFOUND, clang-scan-deps is not in base
# port set CMAKE_CXX_STANDARD 20 but not for modules themselves
# disable cmake scan for modules to build on base-clang
CONFIGURE_ARGS+=	-DCMAKE_CXX_SCAN_FOR_MODULES=OFF

# use pre-fetch depends
CONFIGURE_ARGS+=\
	-DFETCHCONTENT_FULLY_DISCONNECTED=ON \
	-DFETCHCONTENT_SOURCE_DIR_DR_LIBS=${WRKSRC}/dist/dr_libs
# libultraship
CONFIGURE_ARGS+=\
	-DFETCHCONTENT_SOURCE_DIR_IMGUI=${WRKSRC}/dist/imgui \
	-DFETCHCONTENT_SOURCE_DIR_LIBGFXD=${WRKSRC}/dist/libgfxd \
	-DFETCHCONTENT_SOURCE_DIR_PRISM=${WRKSRC}/dist/prism \
	-DFETCHCONTENT_SOURCE_DIR_STORMLIB=${WRKSRC}/dist/StormLib \
	-DFETCHCONTENT_SOURCE_DIR_THREADPOOL=${WRKSRC}/dist/ThreadPool \
	-DFETCHCONTENT_SOURCE_DIR_MONOCYPHER=${WRKSRC}/dist/Monocypher
# Torch
CONFIGURE_ARGS+=\
	-DFETCHCONTENT_SOURCE_DIR_YAML-CPP=${WRKSRC}/dist/yaml-cpp \
	-DFETCHCONTENT_SOURCE_DIR_TINYXML2=${WRKSRC}/dist/tinyxml2

NO_TEST =		Yes

_PATCHES=${WRKSRC}/libultraship/cmake/dependencies/patches
pre-patch:
# because we force SOURCE_DIR, patches don't get applied
	# apply libultraship patches to imgui & StormLib
	@cd ${WRKSRC}/dist/imgui && \
		patch < ${_PATCHES}/imgui-fixes-and-config.patch
	@cd ${WRKSRC}/dist/StormLib && \
		patch < ${_PATCHES}/stormlib-optimizations.patch

pre-configure:
	# setup libultraship file(DOWNLOAD ...) depends in ${WRKBUILD}/_deps
	# -> nothings/stb
	@mkdir -p ${WRKBUILD}/_deps/stb
	@cp ${WRKSRC}/dist/stb/stb_image.h ${WRKBUILD}/_deps/stb/

post-build:
	# Generate soh.o2r
	@${MODCMAKE_BUILD_TARGET} -t GenerateSohOtr

do-install:
	# game
	${INSTALL_PROGRAM} ${WRKBUILD}/soh/soh ${PREFIX}/bin/shipwrightsoh
	${INSTALL_DATA_DIR} ${PREFIX}/${INSTALL_PREFIX}
	${INSTALL_DATA} ${WRKBUILD}/soh/soh.o2r ${PREFIX}/${INSTALL_PREFIX}
	${INSTALL_DATA} \
		${WRKSRC}/dist/SDL_GameControllerDB/gamecontrollerdb.txt \
		${PREFIX}/${INSTALL_PREFIX}
	cp -r ${WRKBUILD}/soh/assets ${PREFIX}/${INSTALL_PREFIX}
	# menu
	${INSTALL_DATA_DIR} ${PREFIX}/share/applications
	${INSTALL_DATA} ${FILESDIR}/shipwright.desktop \
		${PREFIX}/share/applications/shipwright.desktop
	${INSTALL_DATA_DIR} ${PREFIX}/share/pixmaps
	${INSTALL_DATA} ${WRKSRC}/soh/macosx/sohIcon.png \
		${PREFIX}/share/pixmaps/shipwright.png

### targets for port maintainer(s)

_TMP=		/tmp/shipwright
_SHIPWRIGHT_API=https://api.github.com/repos/HarbourMasters/Shipwright/contents
_GAMECTRLDB_API=https://api.github.com/repos/mdqinc/SDL_GameControllerDB/commits
_SHIPWRIGHT_RAW=https://raw.githubusercontent.com/HarbourMasters/Shipwright/${V}
_ULTRASHIP_RAW=	https://raw.githubusercontent.com/Kenix3/libultraship
_TORCH_RAW=	https://raw.githubusercontent.com/HarbourMasters/Torch

versions:
	# make versions
	@mkdir -p ${_TMP} ;						\
	cd ${_TMP} ;							\
									\
	ftp -VMo CMakeLists.shipwright					\
	    ${_SHIPWRIGHT_RAW}/soh/CMakeLists.txt ;			\
	printf "DR_LIBS_ID=\t%s\n" $$(cat CMakeLists.shipwright |	\
		grep -A1 "mackron/dr_libs" |				\
		awk '/GIT_TAG/{print $$2}' ) ;				\
									\
	ftp -VMo gamectrldb ${_GAMECTRLDB_API} ;			\
	printf "GAMECTRLDB_ID=\t%s\n" $$(cat gamectrldb |		\
		awk -F'"' '/sha/{print $$4;exit;}' ) ;			\
									\
	ftp -VMo libultraship ${_SHIPWRIGHT_API}/libultraship?ref=${V} ;\
	_ultraship_id=$$(cat libultraship | tr "," "\n" |		\
		awk -F'["/]' '/html_url/{print $$10}' ) ;		\
	printf "LIBULTRASHIP_ID=%s\n" $${_ultraship_id} ;		\
									\
	ftp -VMo torch ${_SHIPWRIGHT_API}/torch?ref=${V} ;		\
	_torch_id=$$(cat torch | tr "," "\n" |				\
		awk -F'["/]' '/html_url/{print $$10}' ) ;		\
	printf "TORCH_ID=\t%s\n" $${_torch_id} ;			\
									\
	echo "# libultraship" ;						\
	_ULTRASHIP_RAW="${_ULTRASHIP_RAW}/$${_ultraship_id}" ;		\
	ftp -VMo common.cmake						\
	    $${_ULTRASHIP_RAW}/cmake/dependencies/common.cmake ;	\
	printf "IMGUI_ID=\t%s\n" $$(cat common.cmake |			\
		grep -A1 "ocornut/imgui" |				\
		awk '/GIT_TAG/{print $$2}' ) ;				\
	printf "LIBGFXD_ID=\t%s\n" $$(cat common.cmake |		\
		grep -A1 "glankk/libgfxd" |				\
		awk '/GIT_TAG/{print $$2}' ) ;				\
	printf "PRISM_ID=\t%s\n" $$(cat common.cmake |			\
		grep -A1 "KiritoDv/prism-processor" |			\
		awk '/GIT_TAG/{print $$2}' ) ;				\
	printf "STB_ID=\t\t%s\n" $$(cat common.cmake |			\
		awk -F'["/]' '/nothings\/stb/{print $$8}' ) ;		\
	printf "STORMLIB_ID=\t%s\n" $$(cat common.cmake |		\
		grep -A1 "ladislav-zezula/StormLib" |			\
		awk '/GIT_TAG/{print $$2}' ) ;				\
	printf "THREADPOOL_ID=\t%s\n" $$(cat common.cmake |		\
		grep -A1 "bshoshany/thread-pool" |			\
		awk '/GIT_TAG/{print $$2}' ) ;				\
	printf "MONOCYPHER_ID=\t%s\n" $$(cat common.cmake |		\
		grep -A1 "LoupVaillant/Monocypher" |			\
		awk '/GIT_TAG/{print $$2}' ) ;				\
									\
	echo "# Torch" ;						\
	_TORCH_RAW="${_TORCH_RAW}/$${_torch_id}/CMakeLists.txt" ;	\
	ftp -VMo CMakeLists.torch $${_TORCH_RAW} ;			\
	printf "TINYXML2_ID=\t%s\n" $$(cat CMakeLists.torch |		\
		grep -A1 "leethomason/tinyxml2" |			\
		awk '/GIT_TAG/{print $$2}' ) ;				\
	printf "YAMLCPP_ID=\t%s\n" $$(cat CMakeLists.torch |		\
		grep -A1 "jbeder/yaml-cpp" |				\
		awk '/GIT_TAG/{print $$2}' ) ;

.include <bsd.port.mk>

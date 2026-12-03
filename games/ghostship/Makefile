COMMENT =	game PC Port of Super Mario 64

V =		3.0.0
PKGNAME =	ghostship-${V}
DIST_TUPLE =	github HarbourMasters Ghostship ${V} .

# install location
INSTALL_PREFIX=	share/ghostship

# make versions
GAMECTRLDB_ID=	4e87e3c6c2574f49e1cdf8526b6f829b61e5ccb3
LIBULTRASHIP_ID=6b861a64d29d9fe95d100be228eb6d190231cc0d
TORCH_ID=	106621f0f0f9731b8739bec95227c2c5887492df
# ghostship
DR_LIBS_ID=	da35f9d6c7374a95353fd1df1d394d44ab66cf01
CIMGUI_ID=	1.91.9bdock
IXWEBSOCKET_ID=	v11.4.5
# libultraship
IMGUI_ID=	v1.91.9b-docking
PRISM_ID=	aa8370981b2cf57c46172e6aa639d720137f9a92
STB_ID=		0bc88af4de5fb022db643c2d8e549a0927749354
THREADPOOL_ID=	v4.1.0
MONOCYPHER_ID=	0d85f98c9d9b0227e42cf795cb527dff372b40a4
TINYCC_ID=	b535a12296966b9da907d8f16b54e3c12c7d6882
# Torch
LIBGFXD_ID=	96fd3b849f38b3a7c7b7f3ff03c5921d328e6cdf
SPDLOG_ID=	79524ddd08a4ec981b7fea76afd08ee05f83755d
TINYXML2_ID=	10.0.0
YAMLCPP_ID=	yaml-cpp-0.9.0

# Ghostship depends:
# dr_libs, audio decoding libraries for C/C++, each in a single source file, MIT
# SDL_GameControllerDB, mappings to be used with SDL, Zlib licence
# libultraship, reimplementations of libultra (n64 sdk) functions, MIT
# Torch, generic asset processor for games, MIT
# cimgui, c-api for imgui, MIT
# IXWebSocket, websocket and http client and server library, BSD-3
DIST_TUPLE+=	github mackron dr_libs ${DR_LIBS_ID} dist/dr_libs
DIST_TUPLE+=	github mdqinc SDL_GameControllerDB ${GAMECTRLDB_ID} \
		dist/SDL_GameControllerDB
DIST_TUPLE+=	github Kenix3 libultraship ${LIBULTRASHIP_ID} libultraship
DIST_TUPLE+=	github HarbourMasters Torch ${TORCH_ID} Torch
DIST_TUPLE+=	github cimgui cimgui ${CIMGUI_ID} dist/cimgui
DIST_TUPLE+=	github machinezone IXWebSocket ${IXWEBSOCKET_ID} \
		dist/IXWebSocket

# libultraship depends:
# imgui, Bloat-free Graphical User interface for C++, MIT
# prism, preprocessor that uses Prism pseudo language, MIT
# stb, single-file public domain libraries(check stb) for C/C++, MIT
# ThreadPool, thread pool library, MIT
# Monocypher, easy to use, easy to deploy crypto library, BSD-2 & CC-0
# Tiny C Compiler, C Scripting Everywhere, smallest ANSI C compiler, LGPL-2.1
DIST_TUPLE+=	github ocornut imgui ${IMGUI_ID} dist/imgui
DIST_TUPLE+=	github KiritoDv prism-processor ${PRISM_ID} dist/prism
DIST_TUPLE+=	github nothings stb ${STB_ID} dist/stb
DIST_TUPLE+=	github bshoshany thread-pool ${THREADPOOL_ID} dist/ThreadPool
DIST_TUPLE+=	github LoupVaillant Monocypher ${MONOCYPHER_ID} dist/Monocypher
DIST_TUPLE+=	github Net64DD tinycc ${TINYCC_ID} dist/tinycc

# Torch extra depends as standalone binary:
# libgfxd, display list decompiler library, MIT
# spdlog, fast C++ logging library, MIT
# XXX standalone build included to generate .otr ?
DIST_TUPLE+=	github glankk libgfxd ${LIBGFXD_ID} dist/libgfxd
DIST_TUPLE+=	github gabime spdlog ${SPDLOG_ID} dist/spdlog

# Torch common depends:
# yaml-cpp, YAML parser and emitter in C++, MIT
# tinyxml2, C++ XML parser easy to integrate, Zlib licence
DIST_TUPLE+=	github jbeder yaml-cpp ${YAMLCPP_ID} dist/yaml-cpp
DIST_TUPLE+=	github leethomason tinyxml2 ${TINYXML2_ID} dist/tinyxml2

CATEGORIES =	games emulators

MAINTAINER =	xxx

PERMIT_PACKAGE =	Contains SGI code with redistribution restrictions

WANTLIB += ${COMPILER_LIBCXX} GL SDL2 c fmt m mbedcrypto
WANTLIB += mbedtls mbedx509 spdlog tinyxml2 z zip

# C++20
COMPILER =		base-clang ports-gcc

MODULES =		devel/cmake

BUILD_DEPENDS =		devel/boost \
			textproc/nlohmann-json
RUN_DEPENDS =		devel/desktop-file-utils
LIB_DEPENDS =		archivers/libzip \
			devel/sdl2 \
			devel/spdlog \
			security/mbedtls \
			textproc/tinyxml2

USE_GMAKE =		Yes

# upstream default
CONFIGURE_ARGS+=	-DCMAKE_BUILD_TYPE=Release
# system install
CONFIGURE_ARGS+=	-DNON_PORTABLE=ON \
			-DCMAKE_INSTALL_PREFIX=${LOCALBASE}/${INSTALL_PREFIX}
# OpenBSD specific:
# CMAKE_CXX_COMPILER_CLANG_SCAN_DEPS-NOTFOUND, clang-scan-deps is not in base
# port set CMAKE_CXX_STANDARD 20 but not for modules themselves
# disable cmake scan for modules to build on base-clang
CONFIGURE_ARGS+=	-DCMAKE_CXX_SCAN_FOR_MODULES=OFF
# temporarily disable the Vulkan renderer
CONFIGURE_ARGS+=	-DCMAKE_DISABLE_FIND_PACKAGE_Vulkan=TRUE

# use pre-fetch depends
CONFIGURE_ARGS+=\
	-DFETCHCONTENT_SOURCE_DIR_DR_LIBS=${WRKSRC}/dist/dr_libs \
	-DFETCHCONTENT_SOURCE_DIR_CIMGUI=${WRKSRC}/dist/cimgui \
	-DFETCHCONTENT_SOURCE_DIR_IXWEBSOCKET=${WRKSRC}/dist/IXWebSocket
# libultraship
CONFIGURE_ARGS+=\
	-DFETCHCONTENT_SOURCE_DIR_IMGUI=${WRKSRC}/dist/imgui \
	-DFETCHCONTENT_SOURCE_DIR_PRISM=${WRKSRC}/dist/prism \
	-DFETCHCONTENT_SOURCE_DIR_THREADPOOL=${WRKSRC}/dist/ThreadPool \
	-DFETCHCONTENT_SOURCE_DIR_MONOCYPHER=${WRKSRC}/dist/Monocypher \
	-DFETCHCONTENT_SOURCE_DIR_TINYCC=${WRKSRC}/dist/tinycc
# Torch
CONFIGURE_ARGS+=\
	-DFETCHCONTENT_SOURCE_DIR_LIBGFXD=${WRKSRC}/dist/libgfxd \
	-DFETCHCONTENT_SOURCE_DIR_SPDLOG=${WRKSRC}/dist/spdlog \
	-DFETCHCONTENT_SOURCE_DIR_YAML-CPP=${WRKSRC}/dist/yaml-cpp \
	-DFETCHCONTENT_SOURCE_DIR_TINYXML2=${WRKSRC}/dist/tinyxml2

NO_TEST =		Yes

_PATCHES=${WRKSRC}/libultraship/cmake/dependencies/patches
pre-patch:
# because we force SOURCE_DIR, patches don't get applied
	# apply libultraship patches to imgui
	@cd ${WRKSRC}/dist/imgui && \
		patch < ${_PATCHES}/imgui-fixes-and-config.patch

pre-configure:
	# setup libultraship file(DOWNLOAD ...) depends in ${WRKBUILD}/_deps
	# -> nothings/stb
	@mkdir -p ${WRKBUILD}/_deps/stb
	@cp ${WRKSRC}/dist/stb/stb_image.h ${WRKBUILD}/_deps/stb/

post-build:
	# Generate ghostship.o2r
	@${MODCMAKE_BUILD_TARGET} -t GeneratePortO2R

do-install:
	# game
	${INSTALL_PROGRAM} ${WRKBUILD}/Ghostship ${PREFIX}/bin/ghostship
	${INSTALL_DATA_DIR} ${PREFIX}/${INSTALL_PREFIX}
	${INSTALL_DATA} ${WRKBUILD}/config.yml ${PREFIX}/${INSTALL_PREFIX}
	${INSTALL_DATA} ${WRKBUILD}/ghostship.o2r ${PREFIX}/${INSTALL_PREFIX}
	${INSTALL_DATA} \
		${WRKSRC}/dist/SDL_GameControllerDB/gamecontrollerdb.txt \
		${PREFIX}/${INSTALL_PREFIX}
	cp -r ${WRKBUILD}/assets ${PREFIX}/${INSTALL_PREFIX}
	# use TinyCC fork for ghostship
	${LOCALBASE}/bin/patchelf --set-rpath \
		"${LOCALBASE}/lib/ghostship:${LOCALBASE}/lib:${X11BASE}/lib" \
		${PREFIX}/bin/ghostship
	${INSTALL_DATA_DIR} ${PREFIX}/lib/ghostship
	${INSTALL_DATA} ${WRKBUILD}/libultraship/libtcc.so \
		${PREFIX}/lib/ghostship/
	${INSTALL_DATA_DIR} ${PREFIX}/${INSTALL_PREFIX}/.tcc/include
	${INSTALL_DATA} ${WRKBUILD}/.tcc/include/*.h \
		${PREFIX}/${INSTALL_PREFIX}/.tcc/include/
	${INSTALL_DATA_DIR} ${PREFIX}/${INSTALL_PREFIX}/.tcc/lib
	${INSTALL_DATA} ${WRKBUILD}/.tcc/lib/libtcc1.a \
		${PREFIX}/${INSTALL_PREFIX}/.tcc/lib/
	# bundle torch to allow manual ROM conversion
	${INSTALL_PROGRAM} \
		${WRKBUILD}/TorchExternal/src/TorchExternal-build/torch \
		${PREFIX}/${INSTALL_PREFIX}/torch
	# menu
	${INSTALL_DATA_DIR} ${PREFIX}/share/applications
	${INSTALL_DATA} ${FILESDIR}/ghostship.desktop \
		${PREFIX}/share/applications/ghostship.desktop
	${INSTALL_DATA_DIR} ${PREFIX}/share/pixmaps
	${INSTALL_DATA} ${WRKSRC}/logo.png \
		${PREFIX}/share/pixmaps/ghostship.png

### targets for port maintainer(s)

_TMP=		/tmp/ghostship
_GHOSTSHIP_API=	https://api.github.com/repos/HarbourMasters/Ghostship/contents/
_GHOSTSHIP_RAW=	https://raw.githubusercontent.com/HarbourMasters/Ghostship/
_GAMECTRLDB_API=https://api.github.com/repos/mdqinc/SDL_GameControllerDB/commits
_TINYCC_API=	https://api.github.com/repos/Net64DD/tinycc/branches/
_TORCH_RAW=	https://raw.githubusercontent.com/HarbourMasters/Torch/
_ULTRASHIP_RAW=	https://raw.githubusercontent.com/Kenix3/libultraship/

versions:
	# make versions
	@mkdir -p ${_TMP} ;						\
									\
	ftp -VMo ${_TMP}/gamectrldb ${_GAMECTRLDB_API} ;		\
	printf "GAMECTRLDB_ID=\t%s\n" $$(cat ${_TMP}/gamectrldb |	\
		grep -m1 "sha" | awk -F'"' '{print $$4}' ) ;		\
									\
	ftp -VMo ${_TMP}/libultraship					\
	    ${_GHOSTSHIP_API}/libultraship?ref=${V} ;			\
	_ultraship_id=$$(cat ${_TMP}/libultraship | tr "," "\n" |	\
		grep "html_url" | awk -F'["/]' '{print $$10}' ) ;	\
	printf "LIBULTRASHIP_ID=%s\n" $$_ultraship_id ;			\
									\
	ftp -VMo ${_TMP}/torch ${_GHOSTSHIP_API}/Torch?ref=${V} ;	\
	_torch_id=$$(cat ${_TMP}/torch | tr "," "\n" | 			\
		grep "html_url" | awk -F'["/]' '{print $$10}' ) ;	\
	printf "TORCH_ID=\t%s\n" $$_torch_id ;				\
									\
	echo "# ghostship" ;						\
	_GHOSTSHIP_RAW="${_GHOSTSHIP_RAW}/${V}/CMakeLists.txt" ;	\
	ftp -VMo ${_TMP}/CMakeLists.ghostship $${_GHOSTSHIP_RAW} ;	\
	printf "DR_LIBS_ID=\t%s\n" $$(cat ${_TMP}/CMakeLists.ghostship |\
		grep -A1 "mackron/dr_libs" |				\
		awk '/GIT_TAG/{print $$2}' ) ;				\
	printf "CIMGUI_ID=\t%s\n" $$(cat ${_TMP}/CMakeLists.ghostship |	\
		grep -A1 "cimgui/cimgui" |				\
		awk '/GIT_TAG/{print $$2}' ) ;				\
	printf "IXWEBSOCKET_ID=\t%s\n" $$(cat ${_TMP}/CMakeLists.ghostship |\
		grep -A1 "machinezone/IXWebSocket" |			\
		awk '/GIT_TAG/{print $$2}' ) ;				\
									\
	echo "# libultraship" ;						\
	_ULTRASHIP_RAW="${_ULTRASHIP_RAW}/$${_ultraship_id}" ;		\
	ftp -VMo ${_TMP}/common.cmake					\
	    $${_ULTRASHIP_RAW}/cmake/dependencies/common.cmake ;	\
	printf "IMGUI_ID=\t%s\n" $$(cat ${_TMP}/common.cmake |		\
		grep -A1 "ocornut/imgui" |				\
		awk '/GIT_TAG/{print $$2}' ) ;				\
	printf "PRISM_ID=\t%s\n" $$(cat ${_TMP}/common.cmake |		\
		grep -A1 "KiritoDv/prism-processor" |			\
		awk '/GIT_TAG/{print $$2}' ) ;				\
	printf "STB_ID=\t\t%s\n" $$(cat ${_TMP}/common.cmake |		\
		grep "nothings/stb" | awk -F'["/]' '{print $$8}' ) ;	\
	printf "THREADPOOL_ID=\t%s\n" $$(cat ${_TMP}/common.cmake |	\
		grep -A1 "bshoshany/thread-pool" |			\
		awk '/GIT_TAG/{print $$2}' ) ;				\
	printf "MONOCYPHER_ID=\t%s\n" $$(cat ${_TMP}/common.cmake |	\
		grep -A1 "LoupVaillant/Monocypher" |			\
		awk '/GIT_TAG/{print $$2}' ) ;				\
	_tinycc_branch=$$(cat ${_TMP}/common.cmake |			\
		grep -A1 "Net64DD/tinycc" |				\
		awk '/GIT_TAG/{print $$2}' ) ;				\
	ftp -VMo ${_TMP}/tinycc ${_TINYCC_API}$$_tinycc_branch ;	\
	_tinycc_id=$$(jq -er '.commit.sha' ${_TMP}/tinycc) ; 		\
	printf "TINYCC_ID=\t%s\n" "$$_tinycc_id" ;			\
									\
	echo "# Torch" ;						\
	_TORCH_RAW="${_TORCH_RAW}/$${_torch_id}/CMakeLists.txt" ;	\
	ftp -VMo ${_TMP}/CMakeLists.torch $${_TORCH_RAW} ;		\
	printf "LIBGFXD_ID=\t%s\n" $$(cat ${_TMP}/CMakeLists.torch |	\
		grep -A1 "glankk/libgfxd" |				\
		awk '/GIT_TAG/{print $$2}' ) ;				\
	printf "SPDLOG_ID=\t%s\n" $$(cat ${_TMP}/CMakeLists.torch |	\
		grep -m1 -A1 "gabime/spdlog" |				\
		awk '/GIT_TAG/{print $$2}' ) ;				\
	printf "TINYXML2_ID=\t%s\n" $$(cat ${_TMP}/CMakeLists.torch |	\
		grep -A1 "leethomason/tinyxml2" |			\
		awk '/GIT_TAG/{print $$2}' ) ;				\
	printf "YAMLCPP_ID=\t%s\n" $$(cat ${_TMP}/CMakeLists.torch |	\
		grep -A1 "jbeder/yaml-cpp" |				\
		awk '/GIT_TAG/{print $$2}' ) ;

.include <bsd.port.mk>

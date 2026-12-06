COMMENT =	game PC Port of Paper Mario 64

V =		1.0.3
H =		7f038b8
PKGNAME =	paperboat-${V}
DIST_TUPLE =	github HarbourMasters PaperBoat ${V} .

CATEGORIES =	games emulators
HOMEPAGE =	https://www.harbourmasters.org/
MAINTAINER =	xxx
PERMIT_PACKAGE=	Contains SGI code with redistribution restrictions

# make versions
GAMECTRLDB_ID=	01af257a606ebec9b932f274129c383873bbda67
LIBULTRASHIP_ID=7f1bd60e9442d83acd3bee00c9d8a07270d0777e
SSE2NEON_ID=	2272251cc3ad9cba8b8c47c4065811cfb396b802
TORCH_ID=	72960ca16f4723f96aaf4037b76072c230af8c11
# paperboat
DR_LIBS_ID=	da35f9d6c7374a95353fd1df1d394d44ab66cf01
# libultraship
IMGUI_ID=	v1.91.9b-docking
PRISM_ID=	862a22cf1a1d5cd9a3a0284d51876547cbfe076f
STB_ID=		0bc88af4de5fb022db643c2d8e549a0927749354
THREADPOOL_ID=	v4.1.0
MONOCYPHER_ID=	0d85f98c9d9b0227e42cf795cb527dff372b40a4
# Torch
YAMLCPP_ID=	yaml-cpp-0.9.0

# PaperBoat depends:
# SDL_GameControllerDB, mappings to be used with SDL, Zlib licence
# libultraship, reimplementations of libultra (n64 sdk) functions, MIT
# sse2neon, translator from Intel SSE intrinsics to Arm/Aarch64 NEON, MIT
# Torch, generic asset processor for games, MIT
# dr_libs, single-file audio decoders for C/C++, public domain or MIT-0
DIST_TUPLE+=	github mdqinc SDL_GameControllerDB ${GAMECTRLDB_ID} \
		dist/SDL_GameControllerDB
DIST_TUPLE+=	github JeodC libultraship ${LIBULTRASHIP_ID} \
		external/libultraship
DIST_TUPLE+=	github DLTcollab sse2neon ${SSE2NEON_ID} dist/sse2neon
DIST_TUPLE+=	github HarbourMasters Torch ${TORCH_ID} external/torch
DIST_TUPLE+=	github mackron dr_libs ${DR_LIBS_ID} dist/dr_libs

# libultraship depends:
# imgui, Bloat-free Graphical User interface for C++, MIT
# prism, preprocessor that uses Prism pseudo language, MIT
# stb, single-file libraries for C/C++, public domain or MIT
# ThreadPool, thread pool library, MIT
# Monocypher, easy to use, easy to deploy crypto library, BSD-2 & CC-0
DIST_TUPLE+=	github ocornut imgui ${IMGUI_ID} dist/imgui
DIST_TUPLE+=	github KiritoDv prism-processor ${PRISM_ID} dist/prism
DIST_TUPLE+=	github nothings stb ${STB_ID} dist/stb
DIST_TUPLE+=	github bshoshany thread-pool ${THREADPOOL_ID} dist/ThreadPool
DIST_TUPLE+=	github LoupVaillant Monocypher ${MONOCYPHER_ID} dist/Monocypher

# Torch common depends:
# yaml-cpp, YAML parser and emitter in C++, MIT
DIST_TUPLE+=	github jbeder yaml-cpp ${YAMLCPP_ID} dist/yaml-cpp

WANTLIB += ${COMPILER_LIBCXX} GL SDL2 c fmt m spdlog tinyxml2 z zip

# C++20
COMPILER =		base-clang ports-gcc

MODULES =		devel/cmake

BUILD_DEPENDS =		devel/boost \
			textproc/nlohmann-json
RUN_DEPENDS =		devel/desktop-file-utils
LIB_DEPENDS =		archivers/libzip \
			devel/sdl2 \
			devel/spdlog \
			textproc/tinyxml2

CXXFLAGS +=		-DPAPERBOAT_NATIVE_FILE_DIALOG=0

# system install
CONFIGURE_ARGS+=	-DNON_PORTABLE=ON \
			-DCMAKE_INSTALL_PREFIX=${LOCALBASE}/${INSTALL_PREFIX}

# disable Vulkan
CONFIGURE_ARGS+=	-DCMAKE_DISABLE_FIND_PACKAGE_Vulkan=ON

# release metadata
CONFIGURE_ARGS+=	-DCMAKE_PROJECT_GIT_COMMIT_HASH=${H} \
			-DCMAKE_PROJECT_GIT_COMMIT_TAG=${V}

# use pre-fetch depends
CONFIGURE_ARGS+=\
	-DFETCHCONTENT_FULLY_DISCONNECTED=ON \
	-DFETCHCONTENT_SOURCE_DIR_DR_LIBS=${WRKSRC}/dist/dr_libs
# libultraship
CONFIGURE_ARGS+=\
	-DFETCHCONTENT_SOURCE_DIR_IMGUI=${WRKSRC}/dist/imgui \
	-DFETCHCONTENT_SOURCE_DIR_PRISM=${WRKSRC}/dist/prism \
	-DFETCHCONTENT_SOURCE_DIR_THREADPOOL=${WRKSRC}/dist/ThreadPool \
	-DFETCHCONTENT_SOURCE_DIR_MONOCYPHER=${WRKSRC}/dist/Monocypher
# Torch
CONFIGURE_ARGS+=\
	-DFETCHCONTENT_SOURCE_DIR_YAML-CPP=${WRKSRC}/dist/yaml-cpp

NO_TEST =		Yes

INSTALL_PREFIX =	share/paperboat

_PATCHES=${WRKSRC}/external/libultraship/cmake/dependencies/patches
pre-patch:
# because we force SOURCE_DIR, patches don't get applied
	# apply libultraship patches to imgui
	@cd ${WRKSRC}/dist/imgui && \
		patch < ${_PATCHES}/imgui-fixes-and-config.patch

pre-configure:
	@mkdir -p ${WRKBUILD}/_deps/stb
	@cp ${WRKSRC}/dist/stb/stb_image.h ${WRKBUILD}/_deps/stb/

do-install:
	# game
	${INSTALL_PROGRAM} ${WRKBUILD}/Paperboat ${PREFIX}/bin/paperboat
	${INSTALL_DATA_DIR} ${PREFIX}/${INSTALL_PREFIX}/assets
	${INSTALL_DATA} ${WRKSRC}/config.yml ${PREFIX}/${INSTALL_PREFIX}
	${INSTALL_DATA} ${WRKBUILD}/paperboat.o2r ${PREFIX}/${INSTALL_PREFIX}
	${INSTALL_DATA} \
		${WRKSRC}/dist/SDL_GameControllerDB/gamecontrollerdb.txt \
		${PREFIX}/${INSTALL_PREFIX}
	cp -R ${WRKSRC}/assets/yaml ${PREFIX}/${INSTALL_PREFIX}/assets
	# menu
	${INSTALL_DATA_DIR} ${PREFIX}/share/applications
	${INSTALL_DATA} ${FILESDIR}/paperboat.desktop \
		${PREFIX}/share/applications/paperboat.desktop
	${INSTALL_DATA_DIR} ${PREFIX}/share/pixmaps
	${INSTALL_DATA} ${WRKSRC}/logo.png \
		${PREFIX}/share/pixmaps/paperboat.png

### targets for port maintainer(s)

_TMP=		/tmp/paperboat
_PAPERBOAT_API=	https://api.github.com/repos/HarbourMasters/PaperBoat
_PAPERBOAT_RAW=	https://raw.githubusercontent.com/HarbourMasters/PaperBoat
_GAMECTRLDB_API=https://api.github.com/repos/mdqinc/SDL_GameControllerDB/commits
_SSE2NEON_API=	https://api.github.com/repos/DLTcollab/sse2neon/commits
_TORCH_RAW=	https://raw.githubusercontent.com/HarbourMasters/Torch
_ULTRASHIP_RAW=	https://raw.githubusercontent.com/JeodC/libultraship

versions:
	# make versions
	@mkdir -p ${_TMP} ;						\
									\
	ftp -VMo ${_TMP}/gamectrldb ${_GAMECTRLDB_API} ;		\
	printf "GAMECTRLDB_ID=\t%s\n" $$(cat ${_TMP}/gamectrldb |	\
		grep -m1 "sha" | awk -F'"' '{print $$4}' ) ;		\
									\
	ftp -VMo ${_TMP}/libultraship					\
	    ${_PAPERBOAT_API}/contents/external/libultraship?ref=${V} ;	\
	_ultraship_id=$$(cat ${_TMP}/libultraship | tr "," "\n" |	\
		grep "html_url" | awk -F'["/]' '{print $$10}' ) ;	\
	printf "LIBULTRASHIP_ID=%s\n" $$_ultraship_id ;			\
									\
	ftp -VMo ${_TMP}/sse2neon ${_SSE2NEON_API} ;			\
	printf "SSE2NEON_ID=\t%s\n" $$(cat ${_TMP}/sse2neon |		\
		grep -m1 "sha" | awk -F'"' '{print $$4}' ) ;		\
									\
	ftp -VMo ${_TMP}/torch						\
	    ${_PAPERBOAT_API}/contents/external/torch?ref=${V} ;	\
	_torch_id=$$(cat ${_TMP}/torch | tr "," "\n" |			\
		grep "html_url" | awk -F'["/]' '{print $$10}' ) ;	\
	printf "TORCH_ID=\t%s\n" $$_torch_id ;				\
									\
	echo "# paperboat" ;						\
	_PAPERBOAT_RAW="${_PAPERBOAT_RAW}/${V}/CMakeLists.txt" ;	\
	ftp -VMo ${_TMP}/CMakeLists.paperboat $$_PAPERBOAT_RAW ;	\
	printf "DR_LIBS_ID=\t%s\n" $$(cat ${_TMP}/CMakeLists.paperboat |\
		grep -A1 "mackron/dr_libs" |				\
		awk '/GIT_TAG/{print $$2}' ) ;				\
									\
	echo "# libultraship" ;						\
	_ULTRASHIP_RAW="${_ULTRASHIP_RAW}/$$_ultraship_id" ;		\
	ftp -VMo ${_TMP}/common.cmake					\
	    $$_ULTRASHIP_RAW/cmake/dependencies/common.cmake ;		\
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
									\
	echo "# Torch" ;						\
	_TORCH_RAW="${_TORCH_RAW}/$$_torch_id/CMakeLists.txt" ;		\
	ftp -VMo ${_TMP}/CMakeLists.torch $$_TORCH_RAW ;		\
	printf "YAMLCPP_ID=\t%s\n" $$(cat ${_TMP}/CMakeLists.torch |	\
		grep -A1 "jbeder/yaml-cpp" |				\
		awk '/GIT_TAG/{print $$2}' ) ;

.include <bsd.port.mk>

COMMENT =	game PC Port of Mario Kart 64

V =		1.0.0pl20261022
H =		ce0f9358f0505bbdeb76b1aff7a25556cda3fdef
DISTNAME =	SpaghettiKart-${H}
PKGNAME =	spaghettikart-${V}
DIST_TUPLE =	github HarbourMasters SpaghettiKart ${H} .

# install location
INSTALL_PREFIX=	share/spaghettikart

# make versions
DR_LIBS_ID=	da35f9d6c7374a95353fd1df1d394d44ab66cf01
GAMECTRLDB_ID=	01af257a606ebec9b932f274129c383873bbda67
LIBULTRASHIP_ID=60c9bb713ed0850da66559fc17c556d03da649cd
SEMVER_ID=	v1.0.0-rc
SSE2NEON_ID=	2272251cc3ad9cba8b8c47c4065811cfb396b802
TORCH_ID=	2d474ddb8da8b213fbdbb49d0273ce31fa955f35
TOMLPLUSPLUS_ID=v3.4.0
# libultraship
IMGUI_ID=	v1.91.9b-docking
PRISM_ID=	1de054450e7b3c5f777d2e3dfcb228ad120c329d
STB_ID=		0bc88af4de5fb022db643c2d8e549a0927749354
THREADPOOL_ID=	v4.1.0
MONOCYPHER_ID=	0d85f98c9d9b0227e42cf795cb527dff372b40a4
# Torch
LIBGFXD_ID=	96fd3b849f38b3a7c7b7f3ff03c5921d328e6cdf
TINYXML2_ID=	10.0.0
YAMLCPP_ID=	2f86d13775d119edbb69af52e5f566fd65c6953b

# spaghettikart depends:
# dr_libs, audio decoding libraries for C/C++, each in a single source file, MIT
# SDL_GameControllerDB, mappings to be used with SDL, Zlib licence
# libultraship, reimplementations of libultra (n64 sdk) functions, MIT
# semver, semantic Versioning for modern C++, MIT
# sse2neon, translator from Intel SSE intrinsics to Arm/Aarch64 NEON, MIT
# tomlplusplus, header-only TOML config file parser and serializer, MIT
# Torch, generic asset processor for games, MIT
DIST_TUPLE+=	github mackron dr_libs ${DR_LIBS_ID} dist/dr_libs
DIST_TUPLE+=	github mdqinc SDL_GameControllerDB ${GAMECTRLDB_ID} \
		dist/SDL_GameControllerDB
DIST_TUPLE+=	github Kenix3 libultraship ${LIBULTRASHIP_ID} libultraship
DIST_TUPLE+=	github Neargye semver ${SEMVER_ID} dist/semver
DIST_TUPLE+=	github DLTcollab sse2neon ${SSE2NEON_ID} dist/sse2neon
DIST_TUPLE+=	github marzer tomlplusplus ${TOMLPLUSPLUS_ID} dist/tomlplusplus
DIST_TUPLE+=	github HarbourMasters Torch ${TORCH_ID} torch

# libultraship depends:
# imgui, Bloat-free Graphical User interface for C++, MIT
# prism, preprocessor that uses Prism pseudo language, MIT
# stb, single-file public domain libraries(check stb) for C/C++, MIT
# ThreadPool, thread pool library, MIT
# Monocypher, easy to use, easy to deploy crypto library, BSD-2 & CC-0
DIST_TUPLE+=	github ocornut imgui ${IMGUI_ID} dist/imgui
DIST_TUPLE+=	github KiritoDv prism-processor ${PRISM_ID} dist/prism
DIST_TUPLE+=	github nothings stb ${STB_ID} dist/stb
DIST_TUPLE+=	github bshoshany thread-pool ${THREADPOOL_ID} dist/ThreadPool
DIST_TUPLE+=	github LoupVaillant Monocypher ${MONOCYPHER_ID} dist/Monocypher

# tools/Torch extra depends as standalone binary:
# libgfxd, display list decompiler library, MIT
DIST_TUPLE+=	github glankk libgfxd ${LIBGFXD_ID} dist/libgfxd

# tools/Torch common depends:
# yaml-cpp, YAML parser and emitter in C++, MIT
# tinyxml2, C++ XML parser easy to integrate, Zlib licence
DIST_TUPLE+=	github jbeder yaml-cpp ${YAMLCPP_ID} dist/yaml-cpp
DIST_TUPLE+=	github leethomason tinyxml2 ${TINYXML2_ID} dist/tinyxml2

CATEGORIES =	games emulators

MAINTAINER =	xxx

PERMIT_PACKAGE =	Contains SGI code with redistribution restrictions

WANTLIB += ${COMPILER_LIBCXX} GL SDL2 c fmt m ogg spdlog
WANTLIB += tinyxml2 vorbis vorbisenc vorbisfile zip

# C++20
COMPILER =		base-clang ports-gcc

MODULES =		devel/cmake

BUILD_DEPENDS =		devel/boost \
			textproc/nlohmann-json
RUN_DEPENDS =		devel/desktop-file-utils
LIB_DEPENDS =		audio/libogg \
			audio/libvorbis \
			archivers/libzip \
			devel/sdl2 \
			devel/spdlog \
			textproc/tinyxml2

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

# use pre-fetch depends
CONFIGURE_ARGS+=\
	-DFETCHCONTENT_FULLY_DISCONNECTED=ON \
	-DFETCHCONTENT_SOURCE_DIR_DR_LIBS=${WRKSRC}/dist/dr_libs \
	-DFETCHCONTENT_SOURCE_DIR_TOMLPLUSPLUS=${WRKSRC}/dist/tomlplusplus
# libultraship
CONFIGURE_ARGS+=\
	-DFETCHCONTENT_SOURCE_DIR_IMGUI=${WRKSRC}/dist/imgui \
	-DFETCHCONTENT_SOURCE_DIR_PRISM=${WRKSRC}/dist/prism \
	-DFETCHCONTENT_SOURCE_DIR_THREADPOOL=${WRKSRC}/dist/ThreadPool \
	-DFETCHCONTENT_SOURCE_DIR_MONOCYPHER=${WRKSRC}/dist/Monocypher
# Torch
CONFIGURE_ARGS+=\
	-DFETCHCONTENT_SOURCE_DIR_LIBGFXD=${WRKSRC}/dist/libgfxd \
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
	# setup spaghettikart file(DOWNLOAD ...) depends in ${WRKBUILD}/_deps
	# -> Neargye/semver
	@mkdir -p ${WRKBUILD}/_deps/semver
	@cp ${WRKSRC}/dist/semver/include/semver.hpp ${WRKBUILD}/_deps/semver/
	# -> DLTcollab/sse2neon
	@mkdir -p ${WRKBUILD}/_deps/sse2neon
	@cp ${WRKSRC}/dist/sse2neon/sse2neon.h ${WRKBUILD}/_deps/sse2neon/
	# setup libultraship file(DOWNLOAD ...) depends in ${WRKBUILD}/_deps
	# -> nothings/stb
	@mkdir -p ${WRKBUILD}/_deps/stb
	@cp ${WRKSRC}/dist/stb/stb_image.h ${WRKBUILD}/_deps/stb/

post-build:
	# Generate spaghetti.o2r
	@${MODCMAKE_BUILD_TARGET} -t GenerateO2R

do-install:
	# game
	${INSTALL_PROGRAM} ${WRKBUILD}/Spaghettify ${PREFIX}/bin/spaghettikart
	${INSTALL_DATA_DIR} ${PREFIX}/${INSTALL_PREFIX}
	${INSTALL_DATA} ${WRKBUILD}/config.yml ${PREFIX}/${INSTALL_PREFIX}
	${INSTALL_DATA} ${WRKBUILD}/spaghetti.o2r ${PREFIX}/${INSTALL_PREFIX}
	${INSTALL_DATA} \
		${WRKSRC}/dist/SDL_GameControllerDB/gamecontrollerdb.txt \
		${PREFIX}/${INSTALL_PREFIX}
	cp -r ${WRKBUILD}/meta ${PREFIX}/${INSTALL_PREFIX}
	cp -r ${WRKBUILD}/yamls ${PREFIX}/${INSTALL_PREFIX}
	# bundle include/defines.h & torch to allow manual ROM conversion
	${INSTALL_DATA_DIR} ${PREFIX}/${INSTALL_PREFIX}/include
	${INSTALL_DATA} ${WRKSRC}/include/defines.h \
		${PREFIX}/${INSTALL_PREFIX}/include
	${INSTALL_PROGRAM} \
		${WRKBUILD}/TorchExternal/src/TorchExternal-build/torch \
		${PREFIX}/${INSTALL_PREFIX}/torch
	# menu
	${INSTALL_DATA_DIR} ${PREFIX}/share/applications
	${INSTALL_DATA} ${FILESDIR}/spaghettikart.desktop \
		${PREFIX}/share/applications/spaghettikart.desktop
	${INSTALL_DATA_DIR} ${PREFIX}/share/pixmaps
	${INSTALL_DATA} ${WRKSRC}/icon.png \
		${PREFIX}/share/pixmaps/spaghettikart.png

### targets for port maintainer(s)

_TMP=		/tmp/spaghettikart
_KART_API=https://api.github.com/repos/HarbourMasters/SpaghettiKart/contents/
_SSE2NEON_API=	https://api.github.com/repos/DLTcollab/sse2neon/commits
_GAMECTRLDB_API=https://api.github.com/repos/mdqinc/SDL_GameControllerDB/commits
_HM_RAW=	https://raw.githubusercontent.com/HarbourMasters
_KART_RAW=	${_HM_RAW}/SpaghettiKart/
_TORCH_RAW=	${_HM_RAW}/Torch/
_ULTRASHIP_RAW=	https://raw.githubusercontent.com/Kenix3/libultraship/

versions:
	# make versions
	@mkdir -p ${_TMP} ;						\
									\
	ftp -VMo ${_TMP}/kart.cmake					\
	    ${_KART_RAW}${H}/cmake/dependencies/common.cmake || exit 1 ;\
	printf "DR_LIBS_ID=\t%s\n" $$(					\
		grep -A1 "mackron/dr_libs" ${_TMP}/kart.cmake |		\
		awk '$$1 == "GIT_TAG" { sub(/\)$$/, "", $$2); print $$2 }' ) ; \
									\
	ftp -VMo ${_TMP}/gamectrldb ${_GAMECTRLDB_API} ;		\
	printf "GAMECTRLDB_ID=\t%s\n" $$(cat ${_TMP}/gamectrldb |	\
		grep -m1 "sha" | awk -F'"' '{print $$4}' ) ;		\
									\
	ftp -VMo ${_TMP}/libultraship					\
	    ${_KART_API}/libultraship?ref=${H} ;			\
	_ultraship_id=$$(cat ${_TMP}/libultraship | tr "," "\n" |	\
		grep "html_url" | awk -F'["/]' '{print $$10}' ) ;	\
	printf "LIBULTRASHIP_ID=%s\n" $$_ultraship_id ;			\
									\
	printf "SEMVER_ID=\t%s\n" $$(					\
		grep "Neargye/semver" ${_TMP}/kart.cmake |		\
		awk -F'["/]' '{print $$9}' ) ;				\
									\
	ftp -VMo ${_TMP}/sse2neon ${_SSE2NEON_API} ;			\
	printf "SSE2NEON_ID=\t%s\n" $$(cat ${_TMP}/sse2neon |		\
		grep -m1 "sha" | awk -F'"' '{print $$4}' ) ;		\
									\
	ftp -VMo ${_TMP}/torch ${_KART_API}/torch?ref=${H} ;		\
	_torch_id=$$(cat ${_TMP}/torch | tr "," "\n" | 			\
		grep "html_url" | awk -F'["/]' '{print $$10}' ) ;	\
	printf "TORCH_ID=\t%s\n" $$_torch_id ;				\
									\
	printf "TOMLPLUSPLUS_ID=%s\n" $$(				\
		grep -A1 "marzer/tomlplusplus" ${_TMP}/kart.cmake |	\
		awk '$$1 == "GIT_TAG" { sub(/\)$$/, "", $$2); print $$2 }' ) ; \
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
									\
	echo "# Torch" ;						\
	_TORCH_RAW="${_TORCH_RAW}/$${_torch_id}/CMakeLists.txt" ;	\
	ftp -VMo ${_TMP}/CMakeLists.torch $${_TORCH_RAW} ;		\
	printf "LIBGFXD_ID=\t%s\n" $$(cat ${_TMP}/CMakeLists.torch |	\
		grep -A1 "glankk/libgfxd" |				\
		awk '/GIT_TAG/{print $$2}' ) ;				\
	printf "TINYXML2_ID=\t%s\n" $$(cat ${_TMP}/CMakeLists.torch |	\
		grep -A1 "leethomason/tinyxml2" |			\
		awk '/GIT_TAG/{print $$2}' ) ;				\
	printf "YAMLCPP_ID=\t%s\n" $$(cat ${_TMP}/CMakeLists.torch |	\
		grep -A1 "jbeder/yaml-cpp" |				\
		awk '/GIT_TAG/{print $$2}' ) ;

.include <bsd.port.mk>

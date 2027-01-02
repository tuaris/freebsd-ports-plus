PORTNAME=	ptts
DISTVERSIONPREFIX=	v
DISTVERSION=	0.10.2
CATEGORIES=	audio accessibility

MAINTAINER=	daniel@morante.net
COMMENT=	Text to speech on the CPU with the Phonon models
WWW=		https://github.com/gradium-ai/xn-ptts

LICENSE=	APACHE20 MIT
LICENSE_COMB=	dual
LICENSE_FILE_APACHE20=	${WRKSRC}/LICENSE-APACHE
LICENSE_FILE_MIT=	${WRKSRC}/LICENSE-MIT

ONLY_FOR_ARCHS=	amd64

USES=		cargo

USE_GITHUB=	yes
GH_ACCOUNT=	gradium-ai
GH_PROJECT=	xn-ptts

# With a named target, RUSTFLAGS do not apply to programs that run on the build host
CARGO_BUILD_ARGS=	-p ptts --bin ptts --target ${RUST_TARGET}
CARGO_FEATURES=	--no-default-features cli
CARGO_INSTALL=	no
CARGO_TEST=	no

RUST_TARGET=	x86_64-unknown-freebsd

PLIST_FILES=	bin/ptts

OPTIONS_DEFINE=		AVX2
OPTIONS_DEFAULT=	AVX2

AVX2_DESC=	Require a CPU with AVX2 and FMA, which is several times faster
AVX2_VARS=	RUSTFLAGS+="-C target-cpu=x86-64-v3"

do-install:
	${INSTALL_PROGRAM} ${CARGO_TARGET_DIR}/${RUST_TARGET}/release/ptts ${STAGEDIR}${PREFIX}/bin/ptts

.include <bsd.port.mk>

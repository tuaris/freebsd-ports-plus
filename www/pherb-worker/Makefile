PORTNAME=	pherb-worker
DISTVERSION=	0.10.0
CATEGORIES=	www audio
MASTER_SITES=	https://github.com/tuaris/pherb/archive/refs/tags/:pherb
DISTFILES=	v${DISTVERSION}${EXTRACT_SUFX}:pherb
DIST_SUBDIR=	pherb

MAINTAINER=	daniel@morante.net
COMMENT=	Multi-stage ML pipeline worker for Pherb
WWW=		https://github.com/tuaris/pherb

LICENSE=	BSD2CLAUSE
LICENSE_FILE=	${WRKDIR}/pherb-${DISTVERSION}/LICENSE

BUILD_DEPENDS=	protoc:devel/protobuf

USES=		zig:015

ZIG_TUPLE=	opentelemetry:github.com/tuaris/opentelemetry-sdk/archive/8aa960a514e1f2863659251cb0cf4de4de948fe0.tar.gz:opentelemetry-0.0.1-U_uKJy5JDwB3igxXw7o_Tj203IAa0NRFoTqcU9vIN4FR \
		opentelemetry_proto:github.com/tuaris/opentelemetry-proto/archive/2561077ae6e79febeb5837d08538cc6449b7ac6a.tar.gz:opentelemetry_proto-1.10.0-S4Y0uy7cAgD4jC2hb13h9f2oHyFr3QcEkE0lzABrX8f1 \
		protobuf:github.com/tuaris/zig-protobuf/archive/4df733cc7a8864bc4f98b10de3158574b2b656fe.tar.gz:protobuf-3.0.0-0e82avYxKADcUomlRECirD6RerNw4z-KKjUl1e1IQvK- \
		zbench:github.com/hendriknielaender/zBench/archive/2bdf0c62c5bf761d282e889e34fb33bc41484e6f.tar.gz:zbench-0.11.2-YTdc7zolAQDlBF9i0ywXIvDjafL3Kg27S-aFUq6dU5zy \
		zio:github.com/lalinsky/zio/archive/3ac234eae165177cd75742f922851dc5d373fd12.tar.gz:zio-0.8.2-xHbVVC5jGAAYUMZd_BW5eT-HJb_lf-LCGj4PaLOeEkA2 \
		zlib:github.com/madler/zlib/archive/refs/tags/v1.3.1.tar.gz:1220fed0c74e1019b3ee29edae2051788b080cd96e90d56836eea857b0b966742efb

CONFLICTS_INSTALL=	pherb-whisper-worker

USE_RC_SUBR=	pherb_worker

USERS=		pherb
GROUPS=		pherb

SUB_FILES=	pherb_worker
SUB_LIST=	ETCDIR=${ETCDIR} \
		USERS=${USERS}

WRKSRC=		${WRKDIR}/pherb-${DISTVERSION}/cmd/pherb-worker

ETCDIR=		${PREFIX}/etc/pherb

PLIST_FILES=	bin/pherb-worker \
		etc/pherb/worker.conf.sample

post-install:
	@${MKDIR} ${STAGEDIR}${ETCDIR}
	${INSTALL_DATA} ${WRKDIR}/pherb-${DISTVERSION}/config/worker.conf.sample \
		${STAGEDIR}${ETCDIR}/worker.conf.sample

.include <bsd.port.mk>

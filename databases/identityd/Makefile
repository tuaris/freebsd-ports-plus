PORTNAME=	identityd
DISTVERSION=	0.3.0
CATEGORIES=	databases
MASTER_SITES=	https://pacyworld.dev/buenapp/identityd/archive/:identityd
DISTFILES=	a89908969c9d12009bb9cf66f081215e11210607${EXTRACT_SUFX}:identityd
DIST_SUBDIR=	identityd

MAINTAINER=	daniel@morante.net
COMMENT=	Identity database server in Zig on LMDB
WWW=		https://identityd.net/

LICENSE=	BSD2CLAUSE
LICENSE_FILE=	${WRKSRC}/LICENSE

IGNORE_FreeBSD_13=	Requires base OpenSSL 3.5 (libssl.so.35), only in FreeBSD 15 and newer
IGNORE_FreeBSD_14=	Requires base OpenSSL 3.5 (libssl.so.35), only in FreeBSD 15 and newer

USES=		zig:015
USE_RC_SUBR=	identityd

# Keep Zig's runtime safety checks; zig.mk defaults to ReleaseSmall
DO_MAKE_BUILD=	${SETENVI} ${WRK_ENV} ${ZIG_CMD} build ${_MAKE_JOBS} ${ZIG_ARGS:S/--release=fast//:S/-Doptimize=ReleaseSmall/-Doptimize=ReleaseSafe/}

SUB_FILES=	pkg-message

# ${WRKDIR}/identityd is the generated rc script
WRKSRC=		${WRKDIR}/identityd-src

USERS=		identityd
GROUPS=		identityd

PLIST_FILES=	sbin/identityd \
		bin/idctl \
		"@sample etc/identityd/identityd.conf.sample" \
		"@dir(identityd,identityd,0700) /var/db/identityd"
PORTDOCS=	README.md doc/ARCHITECTURE.md doc/OPERATIONS.md doc/PROTOCOL.md \
		doc/SCHEMA.md

OPTIONS_DEFINE=	DOCS

post-extract:
	@if [ -d ${WRKSRC} ]; then \
		${CP} -Rp ${WRKDIR}/identityd/. ${WRKSRC}/; \
		${RM} -rf ${WRKDIR}/identityd; \
	else \
		${MV} ${WRKDIR}/identityd ${WRKSRC}; \
	fi

do-install:
	@(cd ${INSTALL_WRKSRC} && ${SETENVI} ${WRK_ENV} ${MAKE_ENV} ${FAKEROOT} DESTDIR=${STAGEDIR} \
		${ZIG_CMD} build --prefix ${PREFIX} ${ZIG_ARGS:S/--release=fast//:S/-Doptimize=ReleaseSmall/-Doptimize=ReleaseSafe/})

post-install:
	@${MKDIR} ${STAGEDIR}/var/db/identityd
	@${CHMOD} 0700 ${STAGEDIR}/var/db/identityd

post-install-DOCS-on:
	@${MKDIR} ${STAGEDIR}${DOCSDIR}/doc
	${INSTALL_DATA} ${WRKSRC}/README.md ${STAGEDIR}${DOCSDIR}
	${INSTALL_DATA} ${WRKSRC}/doc/ARCHITECTURE.md \
		${WRKSRC}/doc/OPERATIONS.md ${WRKSRC}/doc/PROTOCOL.md \
		${WRKSRC}/doc/SCHEMA.md ${STAGEDIR}${DOCSDIR}/doc

do-test:
	@(cd ${BUILD_WRKSRC} && ${SETENV} ${MAKE_ENV} ${ZIG_CMD} build test ${_MAKE_JOBS} ${ZIG_ARGS:S/--release=fast//:S/-Doptimize=ReleaseSmall/-Doptimize=ReleaseSafe/})

.include <bsd.port.mk>

PORTNAME=	pherb-speak
DISTVERSIONPREFIX=	v
DISTVERSION=	0.10.0
CATEGORIES=	www audio python

MAINTAINER=	daniel@morante.net
COMMENT=	Text to speech stage for Pherb
WWW=		https://github.com/tuaris/pherb

LICENSE=	BSD2CLAUSE
LICENSE_FILE=	${WRKSRC}/LICENSE

RUN_DEPENDS=	ptts:audio/ptts

USES=		python shebangfix

USE_GITHUB=	yes
GH_ACCOUNT=	tuaris
GH_PROJECT=	pherb

SHEBANG_FILES=	examples/pherb-speak.py

NO_ARCH=	yes
NO_BUILD=	yes

PLIST_FILES=	libexec/pherb/pherb-speak.py

do-install:
	@${MKDIR} ${STAGEDIR}${PREFIX}/libexec/pherb
	${INSTALL_SCRIPT} ${WRKSRC}/examples/pherb-speak.py \
		${STAGEDIR}${PREFIX}/libexec/pherb/pherb-speak.py

.include <bsd.port.mk>

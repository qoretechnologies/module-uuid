AUTOMAKE_OPTIONS = foreign

SUBDIRS = src

noinst_HEADERS = src/uuid-module.h

EXTRA_DIST = COPYING.MIT COPYING.LGPL AUTHORS README \
	RELEASE-NOTES \
	src/QC_UUID.qpp \
	test/uuid-test.qtest \
	test/test_uninstall.py \
	CMakeLists.txt cmake/cmake_uninstall.cmake.in \
	docs/Doxyfile.in docs/mainpage.doxygen.tmpl \
	qore-uuid-module.spec

TESTSCRIPTS=test/uuid-test.qtest

ACLOCAL_AMFLAGS=-I m4

if COND_DOXYGEN

# Doxygen 1.17 introduced graph batching. Render one graph per dot process to keep
# graph_legend.svg reproducible with older Graphviz (qore#9535).
DOXYGEN_DOT_BATCH = if version=$$("$(DOXYGEN_CMD)" --version 2>/dev/null); then \
    printf '%s\n' "$$version" | $(AWK) -F. 'NR == 1 && $$1 ~ /^[[:space:]]*[0-9]/ && \
        ($$1 + 0 > 1 || ($$1 + 0 == 1 && $$2 + 0 >= 17)) { print "DOT_BATCH_SIZE = 1" }' >> $@; \
    fi

DOX = uuid
DOXYGEN_QORE_API_FILTER=docs/doxygen-api-filter.q
DOXYGEN_OUTPUT=docs/uuid/html
DOXYFILES = docs/doxyfile docs/mainpage.doxygen
DOXYFILES += docs/guide-uuidreleasenotes.dox
QDX = qdx
DX_CLEANFILES = ${DOXYFILES}

docs/uuid/html: $(DOXYFILES)
	cd docs; $(DOXYGEN_CMD) doxyfile;
	$(QDX) --post $(DOXYGEN_OUTPUT)/*html
	$(QDX) --post $(DOXYGEN_OUTPUT)/search/*html

doxygen-doc: $(DOXYGEN_OUTPUT)

EXTRA_DIST += $(DOXYGEN_OUTPUT)

html-local: $(DOXYGEN_OUTPUT)

install-html-local:
	for dox in $(DOX); do $(MKDIR_P) $(DESTDIR)$(datadir)/$(PACKAGE)/docs/$$dox/html/search; done
	for dir in $(DOXYGEN_OUTPUT); do \
	   for f in $$dir/*; do if [ -f $$f ]; then $(INSTALL_DATA) $$f $(DESTDIR)$(datadir)/$(PACKAGE)/$$dir; fi; done; \
	   for f in $$dir/search/*; do $(INSTALL_DATA) $$f $(DESTDIR)$(datadir)/$(PACKAGE)/$$dir/search; done; \
	done

clean-local:
	$(RM) -rf $(DOXYGEN_OUTPUT)

uninstall-local:
	$(RM) -rf $(DESTDIR)$(datadir)/$(PACKAGE)/docs

else
doxygen-doc:
	echo no doxygen support
endif

mostlyclean-local:
	$(RM) -rf ${DOXYGEN_OUTPUT} ${DX_CLEANFILES}

libtool: $(LIBTOOL_DEPS)
	$(SHELL) ./config.status --recheck

docs/mainpage.doxygen: docs/mainpage.doxygen.tmpl
	$(QDX) -d $< $@

docs/guide-uuidreleasenotes.dox: docs/guide-uuidreleasenotes.dox.tmpl
	$(QDX) -d $< $@

docs/doxyfile: docs/doxyfile.tmpl Makefile
	sed -e s/__VERSION__/${VERSION}/ -e s:__USERMODDIR__:${usermoddir}: $< > $@
	$(DOXYGEN_DOT_BATCH)

tests:
	@set -e; for i in $(TESTSCRIPTS); do qore -b --enable-debug $$i --format=plain; done

tests-ci:
	@set -e; for i in $(TESTSCRIPTS); do qore -b --enable-debug $$i --format=junit --verbose; done

# Documentation guide sources shipped with the module.
EXTRA_DIST += docs/guide-uuidreleasenotes.dox.tmpl

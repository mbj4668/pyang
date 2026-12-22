test:
	$(PYANG) ietf-example.yang
	@tmp=$$(mktemp -d) || exit 1; \
	trap 'rm -rf "$$tmp"' EXIT; \
	sed 's/prefix ex;/prefix ex; include ietf-child;/' ietf-example.yang \
	  > "$$tmp/ietf-example.yang" || exit 1; \
	for mode in --lint --ietf; do \
	  sed 's/2026-03-16/2026-03-15/' ietf-example.yang | \
	    $(PYANG) $$mode -Wnone || exit 1; \
	  for date in 2026-03-15 2026-03-16; do \
	    sed "s/2026-03-16/$$date/" ietf-child.yang > "$$tmp/ietf-child.yang" \
	      || exit 1; \
	    (cd "$$tmp" && $(PYANG) $$mode -Wnone --print-error-code \
	      ietf-example.yang) > "$$tmp/out" 2>&1; \
	    rc=$$?; test $$rc -eq 1 || { echo "$$mode $$date exit $$rc"; exit 1; }; \
	    diff "expected-$$date.txt" "$$tmp/out" || exit 1; \
	  done; \
	done

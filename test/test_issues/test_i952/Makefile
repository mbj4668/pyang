test:
	$(PYANG) --strict templates.yang
	@out=$$(mktemp) || exit 1; \
	trap 'rm -f "$$out"' EXIT; \
	for file in example.yang consumer.yang owner.yang; do \
	  $(PYANG) --strict --print-error-code $$file >> "$$out" 2>&1; \
	  test $$? -eq 1 || exit 1; \
	done; \
	diff expected.txt "$$out"

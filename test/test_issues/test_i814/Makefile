PYANG ?= pyang

test:
	# Issue 814: --ietf crashed with AttributeError on i_type_spec when
	# validating a must XPath that uses deref() on a non-leafref target.
	$(PYANG) --ietf --print-error-code inventory.yang 2> i814.out; true
	grep XPATH_DEREF_TARGET i814.out > /dev/null
	rm -f i814.out

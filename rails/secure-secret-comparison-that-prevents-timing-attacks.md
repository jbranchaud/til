# Secure Secret Comparison That Prevents Timing Attacks

Let's say I have an endpoint that authenticates against an API token included in
the request. I look up the entity making the request and then compare their
secret token with the provided API token. If they match, then the request can
proceed. If they don't match, then I reject the request.

What an attacker might try to exploit is the nanosecond-level differences in
rejected requests. If I naively compare two API tokens on a byte-by-byte basis
(e.g. with `a == b`), then there could be some detectable differences in a
complete mismatch versus partial matches.

Beyond rate-limiting these kinds of requests, we can also eliminate timing
differences in the comparisons. Rails supports this with
[`ActiveSupport::SecurityUtils.secure_compare`](https://api.rubyonrails.org/classes/ActiveSupport/SecurityUtils.html#method-c-secure_compare).

> Secure string comparison for strings of variable length. While a timing attack
> would not be able to discern the content of a secret compared via
> secure_compare, it is possible to determine the secret length. This should be
> considered when using secure_compare to compare weak, short secrets to user
> input.

This uses
[`OpenSSL.secure_compare`](https://docs.ruby-lang.org/en/master/OpenSSL.html#method-c-fixed_length_secure_compare)
under the hood which in turn uses the
[`CRYPTO_memcmp`](https://docs.openssl.org/3.3/man3/CRYPTO_memcmp/).

> The CRYPTO_memcmp function compares the len bytes pointed to by a and b for
> equality. It takes an amount of time dependent on len, but independent of the
> contents of the memory regions pointed to by a and b.

See [this gist](https://gist.github.com/jbranchaud/c49677c0199acc4de307100d752769bd) for a
script and output that demonstrates the way the timing differences can be
observed.

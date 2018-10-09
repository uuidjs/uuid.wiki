# "No secure RNG" Error

This error means the current platform does not provide a "[secure](https://en.wikipedia.org/wiki/Cryptographically_secure_pseudorandom_number_generator)" random number generator.    Specifically, it means the only random number source `uuid` detected is `Math.random()`, which has [notoriously poorly defined behavior](https://v8project.blogspot.com/2015/12/theres-mathrandom-and-then-theres.html).

This is important because insecure (read, "low quality") random numbers **defeat the purpose of UUIDs**.  They increase the risk of UUID collisions which, in turn compromises application security and data integrity.  This is why `uuid` does not support or endorse the use of `Math.random()` in UUID generation.

## Providing a custom RNG

To work around this issue, you'll need to supply a custom `rng` function as one of the options.  The basic pattern for this is as follows:
```
// Write a function that returns an Array[16] of random values (0-255)
function myRNG() {
  return [... 16 random values here ...];
}

// Pass that function as the `rng` option
uuidv4({rng: myRNG});
```

## "Which RNG should I use?"

There does not appear to be a canonical answer to this question.  While there are numerous JS RNG implementations, they generally suffer from one or more of the following shortcomings:

  * Too simple - Thus, not cryptographically secure
  * Too large - Thus, resulting in unacceptable code bloat
  * Too platform dependent - E.g.  mouse events for entropy)

As a result, we are not able to recommend a specific solution at this point in time.  That said,  the [Stanford JS Cryptographic Library](https://github.com/bitwiseshiftleft/sjcl/) (SJCL) is notable for it's maturity and quality, especially the use of [multiple sources of entropy](https://github.com/bitwiseshiftleft/sjcl/blob/cc887b518c026407e4ad11ecef37ad9e40d4bd40/core/random.js#L246-L250).  However, it weighs in at ~300KB of code, so may be unsuitable for many readers.

Regardless, here's an example of how it would be incorporated into `uuid`:

```
<%!DOCTYPE html />
<!--
  -- Pull in `uuid` and `sjcl` from the wzrd.in CDN.
  -- (Not recommended in production)
  -->
<script src="http://wzrd.in/standalone/uuid%2Fv4@latest"></script>
<script src="https://wzrd.in/standalone/sjcl@latest"></script>

<script>
// Function to generate an Array[16] of bytes using sgcl, for use by `uuid` module
function sjclRNG() {
  var rndsOut = new Array(16);

  // Generate 4 32-bit random numbers
  var rndsIn = sjcl.random.randomWords(4);

  // ... convert them to Array[16] of byte values
  for (var i = 0, r; i < 16; i++) {
    if (i % 4 === 0) r = rndsIn.pop();
    rndsOut[i] = r & 0xff;
    r >>>= 8;
  }

  return rndsOut;
}

// Pass the custom sjclRNG function as `rng` option
console.log(uuidv4({rng: sjclRNG}));
</script>
```


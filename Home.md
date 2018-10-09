## "No secure RNG" error

If you're seeing this error, it means you are attempting to generate uuids on a platform that does not have a modern, cryptographic-quality, random number generator (RNG) API.  Or, in layman's terms, it means the only random number source available to `uuid` is `Math.random()`, which [is not a great source of random #'s](https://v8project.blogspot.com/2015/12/theres-mathrandom-and-then-theres.html).

*"So, what's the big deal?"*

**A poor-quality RNG defeats much of the value of UUIDs.  It increases the risk of UUID collisions. It also risks compromising application security and data integrity.  In short, relying on a poor RNG to create UUIDs is a really bad idea!**

*"I don't care. Just make the error go away."*

Are you sure?  Are you really, really, sure???  Okay, you've been warned. You can disable this error by providing your own RNG:
```
var uuidv4 = require('uuid/v4')
function nilRNG() {
  return new Array(16).fill(0)
}
uuidv4({rng: nilRNG})
```

*"Actually, I do care!  How do I generate good UUIDs here?!?"*

Fixing this requires that you provide `uuid` with a high-quality source of random #'s.  Unfortunately this is a non-trivial problem.  The best option as of this writing seems to be the Stanford JS Cryptographic Library (SJCL).  However this is a big (~300KB) library, which is why it's not bundled with this module.  Assuming you're okay with this, here's how it would work:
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
  var rndsIn = sjcl.random.randomWords(4);
  var rndsOut = new Array(16);
  for (var i = 0, r; i < 16; i++) {
    if (i % 4 === 0) r = rndsIn.pop();
    rndsOut[i] = r & 0xff;
    r >>>= 8;
  }
  return rndsOut;
}

// Now pass the custom sjclRNG function to uuidv4.  Works the same for uuidv1, too.
console.log(uuidv4({rng: sjclRNG}));
</script>
```
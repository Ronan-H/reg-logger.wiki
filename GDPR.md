As this project involves storing and automatically processing “**personal data**”, there may be issues
with data protection, privacy, GDPR, etc. We will be investigating these issues as we continue development on the project.

### Some important sections from gdpr-info.eu:

*“This Regulation applies to the processing of **personal data** wholly or partly by **automated
means**...”*

*“This Regulation applies to the processing of personal data in the context of the activities of an
establishment of a **controller** or a **processor** in the Union...”*

Note “**controller**” and “**processor**” can both be a “**natural or legal person**”, therefore it can apply
to anyone, even if there’s no business, organization, or goods or services involved, etc.

With that wording, of course the fact that **the data is not public is irrelevant**.

*“This Regulation does not apply to the processing of personal data by a natural person in the
course of a **purely personal or household activity**”*

(This is the part that excludes people using CCTV for their homes etc.)

Another note: GDPR explicitly mentions **number plates** as being “**personal data**”.

### Hashing registration text to avoid GDPR classification
Since it seems as though GDPR likely does apply to the project, we may manipulate the way we store data in order for it to no longer be classified as "**personal data"**.

One idea we have to accomplish this is to hash the registration plate text, and discard the captured DLSR image.

I believe applying a standard hash function (eg. SHA256) to the reg does not stop it being
personal data, as this hash could be easily reversed using a brute force attack, or one could simply
hash a person’s reg to find their corresponding data in the database. **This would probably be
classified as “pseudonymisation”, and GDPR still applies**.

However, for the development of the project, we could use a hash function whose output range is
extremely small, eg. In the range 0 to 999. This makes reversing the hash impossible as there are
so many possible reg numbers each hash in the database could be; the data becomes practically
ambiguous/anonymous. 

The number 791 for example is clearly not personal data. There is no way
to use this number to identify a single person “**directly or indirectly**”. At the same time, 99.9% of
cars passing won’t have a hash collision, and on a quiet road, it’s unlikely to be a problem.

Hypothetical customers using this product at home do not have to do this, as they are using the
system for “**purely personal**” reasons, ie. Home security; GDPR does not apply for them.
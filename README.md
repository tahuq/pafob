# gokot

gokot is an offline reader of JSON Web Tokens, stating clearly if one is valid right now and when that will change.

## The five minute hunt

You get an unauthorised response while the credential appears perfectly ordinary, as they all do. Typical culprits are a lapsed lifetime, a start time not yet reached or the wrong intended recipient. Each can be read from the claims after converting epoch numbers to dates.

## Usage

```sh
gokot "$ID_TOKEN"
kubectl get secret ci -o template='{{.data.token}}' | gokot -
gokot --leeway 30 --aud reports-service jwt.dat
```

Piping the token in avoids leaving it in your command log.

## What is reported

- A verdict of live, lapsed or premature, plus how long.
- The three lifetime claims shown in both your zone and Zulu.
- Issuer, subject, audience and scopes.
- The signing algorithm and key id from the header.

## Signature

Reading claims says nothing about whether they were forged. Pass `--key public.pem` or a JWKS file to verify the signature, and without one the output carries an unverified banner. The algorithm is taken from your key and not from the token header, which closes the old trick of switching to a symmetric method or to none.

## Warnings

A token with no expiry, a lifetime longer than a day, sensitive looking data in the payload or an algorithm of none are each pointed out. The payload is only encoded, so anyone holding the token can read it.

## Clock skew

A token rejected as not yet valid moments after issue points to a clock that is behind on the receiving side. `--at` evaluates the token at a chosen instant, so you can ask what the server would have seen at the time in its log.

## Opaque and encrypted forms

Opaque tokens are not JWTs, and the tool says so instead of printing decoding errors. Encrypted tokens with five segments show their header only.

## Exit status

0 for a usable token, 1 for expired or premature, 2 for a bad signature and 3 for input that is not a token.

## No network

It never fetches keys on its own. Obtain the public keys separately, inspect them and hand them over. A tool that follows a URL named inside an untrusted token is exactly how verification gets subverted, so there is no option to do it.

## Installing

It is one script using the standard library for decoding, with an optional cryptography package for signature checks.

## Batches

A file with one token per line is processed as a batch, and each gets a single summary line with its subject, status and remaining time. This is handy when service accounts have been issued at different times and someone needs to know which to rotate first. Sorting is by expiry.

## In scripts

`--min-remaining 300` turns the check into a guard that fails when less than five minutes are left, so a long deployment does not start with a credential that will die halfway. The message says how much time remains.

## Redacted output

For sharing, a redaction switch shows the structure and times but blanks the contents. The token itself is never echoed back.

## Time display

Durations are rounded to the two largest units, such as 3 hours 12 minutes, because more precision does not help anyone decide what to do.

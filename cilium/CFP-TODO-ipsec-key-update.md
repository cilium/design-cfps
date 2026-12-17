# CFP-TODO: Update IPsec key

**SIG: SIG-ENCRYPTION**

**Begin Design Discussion:** 2026-12-15

**Cilium Release:** 1.21

**Authors:** Paul Chaignon <paul.chaignon@gmail.com>

**Status:** Draft

## Summary

We want to update the per-tunnel IPsec keys used in Cilium. This CFP details
the changes we want to make and the process to update the keys without
requiring any actions from users.

## Motivation

We want to harden our IPsec per-tunnel key derivation by using HKDF instead of
a custom key derivation relying on SHA256 and SHA512. Since it will affect all
IPsec tunnel, it requires a bit of preparatory work. We should take this
opportunity to make other changes we've been meaning to make, to the keys or to
the XFRM states and policies.

We want to make the key update transparent to users. It shouldn't require any
action from them outside of upgrading. Updates that require user actions tend
to be delayed, which has a maintainance cost as we need to support two
implementations in parallel. Relying only on the usual upgrade process also
eases testing because our CI already covers this process well.

## Goals

The following updates to the keys and XFRM states are planned. See below
sections for details.

* Use HKDF to derive per-tunnel IPsec keys from the global user-provided key.
* Increase the anti-replay window to 4096.
* Tie the IPsec per-tunnel keys to the CiliumNode generation ID.
* Derive different authentication and encryption per-tunnel keys even if the
  user provides the same global key for both.
* Set the XFRM state `dir` field.
* Transparently upgrade to the new key system over multiple Cilium minor
  releases.

## Non-Goals

* Support the update to the new key system over a single upgrade.


## Proposal

### Overview

The first section below describes the upgrade to the new key system. Subsequent
sections detail the changes we want to make.


### Transparently Upgrade

To make the update to the new key system transparent, we need to upgrade in
two stages. In the first stage, we add support for the new key system on
ingress by installing XFRM states to decrypt packets encrypted with the new
keys. In the second stage, we start encrypting packets on egress with the new
keys.

A transparent way to implement this two-stages update is to rely on Cilium
upgrades. The first stage would happen in ex. version v1.21 and the second
stage in version v1.22.

To differentiate between the two sets of XFRM states on ingress, we will rely
on the SPI. The current key system will retain its SPI. The new key system will
use the same SPI but with the most-significant bit of the 32-bits value set to
1. Therefore, if the SPI is currently set at 0x3, in the first stage, we will
have XFRM IN states with SPIs 0x3 (key unchanged) and 0x80000003 (new key).

In the second stage, XFRM OUT states with SPI 0x80000003 will be added to
encrypt packets with the new keys. To direct egressing packets to the correct
XFRM OUT states, XFRM OUT policies will be installed with a higher priority and
SPI 0x80000003 in [their template][xfrm-templates].

Packets will only start being encrypted with the new keys once the new XFRM OUT
policies are installed. We can clean up stale XFRM OUT policies and XFRM IN/OUT
states in a later release (or using a CLI for large scale clusters).

(As some may have noticed, this is implementing a simpler version of the SPI
versioning discussed at https://github.com/cilium/cilium/issues/36838.)


### Standardize the Key Derivation Function

Our per-tunnel keys are [currently derived][current-hkdf] from the global
user-provided key using SHA256 or SHA512 over the concatenation of the global
key and some contextual data (node IPs and boot IDs). The result is then
concatenated to the expected key size.

Although this works and ensures domain separation of generated keys, it is
obviously not the standard way of deriving keys. We should switch to use HKDF
from `crypto/hkdf` instead.


### Increase the Anti-Replay Window

When there are a lot of out-of-order packets, it's possible for the 1024
anti-replay window to not be large enough. In this case, packets are dropped by
the kernel as they fail the integrity check (`XfrmInStateProtoError`).

We will therefore increase the anti-replay window to 4096 to mitigate this.


### Tie the Per-Tunnel Keys to the CiliumNode Objects

TODO


### Differentiate the Authentication and Encryption Keys

Currently, if a user mistakenly uses the same global keys for authentication
and encryption (in non AEAD mode), we will derive identical per-tunnel keys for
both. We should remove this footgun.

We can avoid this by appending a static string (`auth`/`crypt`) to the
contextual data, thereby ensuring the per-tunnel keys for authentication and
encryption are always different.


[xfrm-templates]: https://pchaigno.github.io/xfrm/2024/10/30/linux-xfrm-ipsec-reference-guide.html#policy-templates
[current-kdf]: https://github.com/cilium/cilium/blob/v1.20.5/pkg/datapath/linux/ipsec/ipsec_linux.go#L291-L312

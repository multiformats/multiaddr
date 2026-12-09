# gip and git

These two protocols write a GIP (Grid Identity Protocol) endpoint in a multiaddr. `/gip` carries a GID, the identity. `/git` carries a GIT, one Grid Identity Tag. GIP is post-quantum only and authenticates peers in its own handshake. The full specification is at https://gridid.tech/gip/multiaddr/.

From the did:grid specification (https://gridid.tech/did/grid/): a GID is "a 32-octet identity value derived from an owner verification key (section 3.2). The `did:grid` DID is the text form of a GID." A GIT is "a value derived the same way from a device's verification key. GIP uses GITs as network addresses. The `gits` entries of a `did:grid` document are 32 octets."

The relationships are many to many. A GID controls many GITs, a host can serve several GIDs and GITs, and a GID can be served by many hosts. Nothing in these components implies one host per identity or one identity per host.

## Representation

| | gip | git |
|---|---|---|
| code | 482 (0x01e2) | 483 (0x01e3) |
| size | 256 bits, fixed | 256 bits, fixed |
| binary | the 32 octets | the 32 octets |

There is no length prefix. A GIT is KangarooTwelve("gip.git.v1" || varint multicodec code || verification key) with a 32-octet output, the same derivation as a GID and the same value as a `gits` entry of a did:grid document.

The string form of both is the 52-character lowercase Crockford base32 encoding (alphabet `0123456789abcdefghjkmnpqrstvwxyz`, most significant bit first, five bits per character, the last four bits of the 52nd character zero, so that character is `0` or `g`). It is the canonical form of the did:grid method-specific identifier. There is no multibase prefix. Parsers (stricter than did:grid resolvers, which also accept aliases and a display form) accept uppercase and mixed case and lowercase it; they reject any other character, any other length, and a final character other than `0` or `g`.

## Usage

- `/git/<git>` names one specific tag, derived from one verification key, which one or more hosts may serve. The dialer must verify that the key the peer proves has that GIT.
- `/gip/<gid>/git/<git>` means this identity through that tag. The dialer must verify the tag as above and that it is an active tag of the GID.
- `/gip/<gid>` alone accepts any active tag of the GID.
- A host advertises one multiaddr per binding it serves.
- `/gip` appears at most once and before `/git`; `/git` appears at most once.
- Examples: `/ip6/<addr>/udp/<port>/gip/<gid>/git/<git>`, `/ip4/<addr>/udp/<port>/quic-v1/gip/<gid>/git/<git>`, `/dns4/<host>/tcp/443/tls/ws/gip/<gid>`.

Security below these components (`/tls`, QUIC's TLS) gives confidentiality only and never replaces the identity check.

## Example

`/ip6/::1/udp/8000/gip/g32kyhgxsdjtp220swzfsmqnhd2n3s1b6pjx508mnst0dnt2mp8g/git/v2ngd5p1wr6cjzsz76nyh520n2hwe76zdxp6vrr3d1mbe01hq060`

```
29 00000000000000000000000000000001   ip6 ::1
91 02 1f 40                           udp 8000
e2 03 <32-byte GID>                   gip
e3 03 <32-byte GIT>                   git
```

Full bytes (gip+git; the two values are the example identifiers of the did:grid specification used as arbitrary 32-byte values, so this tests encoding only):
`290000000000000000000000000000000191021f40e20380c53f461dcb65ab0840cf3efcd2f58b4551e42b35a5d28114ae7406d742a591e303d8ab0696c1e60cc97f3f39abe89440a8a3c71cdf6f6c6de3036868b70031b80c`

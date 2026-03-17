# ZK Proof for ECDSA Signatures

The claim in this exercise is: 

*"I know an address X (and its corresponding key/signature) that signed message M" — without revealing X"*

## Inputs

Prepare the signature data to use in `inputs.txt`. My wallet account is called `qa`.

```bash
nargo check
cast keccak "hello" 
cast wallet address --account qa
cast wallet public-key --account qa
cast wallet sign --no-hash 0x1c8aff950685c2ed4bc3174f3472287b56d9517b9c948127319a09a7a36deac8 --account qa
```

## Proof

Past these values into the `inputs.txt` then run the following to generate the `Prover.toml` and execute to generate the witness:

```bash
./generate_inputs.sh inputs.txt
nargo execute 
bb write_vk -b ./target/zk_sig_verifier.json -o ./target
bb prove -b ./target/zk_sig_verifier.json -w ./target/zk_sig_verifier.gz -o ./target
```

## Verify

Now you shape shift into Bob and verify the proof. Remember Bob will only know the circuit, the proof and the `hashed_message` and he will need to generate the `vk` on his side before running `bb verify`.

```bash
bb verify -k ./target/vk -p ./target/proof
```

Confirm the public input (`hashed_message`) matches what you expect. `bb verify` alone doesn't tell you *which* message was signed. The simplest way is via nargo — put the expected hashed_message in Prover.toml and run: `nargo verify`

## Summary

The practical flow (if this was a real thing) would be

1. Alice and Bob agree on the circuit upfront (it's public, like a standard). Both compile it, Bob runs: `bb write_vk`
1. Alice generates her proof.
1. Alice sends the proof and the public inputs (only `hashed_message` in this example) to Bob,
1. Bob verifies the proof `bb verify -k vk -p proof` (**NOTE** the `proof` file already includes the public input, `hashed_message`.
1. Bob should also confirm the public inputs match the expected `hashed_message`. There is no dedicated `bb` command for this — the cleanest approach is `nargo verify` with the expected `hashed_message` in `Prover.toml`, which handles both checks together.
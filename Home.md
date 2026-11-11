The **model_railroading** addon for [Leah](https://github.com/bmasters-dev/leah-language): Leah runs model trains as a DCC command station. It is a 3rd-party addon, installed by its address:

```
leah --install-addon https://github.com/bmasters-dev/model-railroading
```

These pages are for version 0.13.0. Leah's own language is in the [Leah Language Reference](https://github.com/bmasters-dev/leah-language/wiki/Home).

## Start here

- [Model railroading](Model-railroading): Leah runs model trains as a DCC command station.

## Functions

- [DCC board functions](DCC-board-functions)
- [Decoder functions](Decoder-functions)

## Objects

- [consist](consist): Several locomotives run as one train, such as a double-header or a lash-up of diesels.
- [dcc_base](dcc_base): A DCC base station, the command station's heart.
- [dcc_program_job](dcc_program_job): A program being loaded onto a board in the background, as [load_dcc_program](DCC-board-functions#load_dcc_program) gives it back.
- [decoder_definition](decoder_definition): A decoder's settings by name.
- [decoder_programmer](decoder_programmer): Reads and writes a whole decoder by its settings' names, as a [decoder_definition](decoder_definition) gives them.
- [locomotive](locomotive): A train on a [dcc_base](dcc_base), by its decoder's DCC address.
- [phone_throttle_server](phone_throttle_server): A server that lets phone throttle apps drive the locomotives on a [dcc_base](dcc_base) over the local network.
- [roster](roster): A record of each of your locomotives, kept in a file.
- [roster_entry](roster_entry): One locomotive's record in a [roster](roster).

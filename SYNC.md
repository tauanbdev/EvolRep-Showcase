# What happens after an offline edit?

Consider a set last synced at 60 kg. The following values are illustrative.

| Local | Cloud | Expected decision |
| --- | --- | --- |
| 65 kg | 60 kg | Push the local change. |
| 60 kg | 62 kg | Accept the cloud change. |
| 65 kg | 65 kg | Keep the matching result. |
| 65 kg | 62 kg | Report a conflict. |

The merge function compares record fingerprints with the last synchronized baseline. It returns pending writes, merged records, the next baseline and conflict identifiers. The caller can provide a local or cloud preference when resolving a conflict.

A useful integration check is to edit the same set on two offline devices, reconnect in reverse order and verify that the selected resolution survives another sync. This is a proposed device check, not a claim of production validation.

[Back to the case study](README.md)

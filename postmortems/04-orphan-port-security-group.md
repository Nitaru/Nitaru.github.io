# A security group that could not be deleted

**Status:** resolved.
**Platform:** an OpenStack-based virtualization platform (Neutron).

## Summary

A customer could not delete a security group: "in use". The user was an orphan network port left behind by a VM that had been
deleted. The port still held a public IP and the security group, and it was also behind a recurring "port check failed" alert.

## Method

The CLI version in use could not answer "which ports use this security group?" directly: `port list` had no `--security-group`
filter, and `--long` did not show security groups. So I looped `port show` over all 165 ports in the project and checked each one,
which proved the orphan port was the only blocker rather than just the first one found.

## Fix

Deleted the orphan port after the customer confirmed the public IP was no longer needed. The security group could then be deleted,
and the "port check failed" alert stopped, because its cause was the same port.

## In short

When the tool cannot filter for the thing you need, enumerate and check everything, and say how many you checked. "It is the only
one of 165" is a much stronger statement than "I found one".

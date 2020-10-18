# Profiles and Platform Specification Technical Subcommittee

## Short Form
The Profiles and Platform Specification Technical Subcommittee will create and maintain a specification standardizing the interface between
hardware platforms and operating systems.

## Charter
The Profiles and Platform Specification Technical Subcommittee (P2TS) will create and maintain a specification detailing the contract
between hardware, firmware, and operating systems, so that platform providers know what is needed for
operating systems or other software to run on their hardware, and operating system providers and software
developers know what to expect of the hardware and firmware.

In order to describe this contract, the specification will first define the notion of a _profile_.  A profile in
brief is a specific set of interfaces between hardware and firmware, firmware and operating systems, and operating
systems and the end user.  When a platform is said to support a given profile, it has correctly implemented the set
of interfaces specific to that profile.

The platform specification will then in turn detail the interfaces used by the profiles being defined.  The goal
will be to describe them in sufficient detail that platform providers and software developers will know what to build.

## Short-Term Goals
* Provide a clear description of profiles.
* Define a profile for Linux-based 64-bit platforms.
* Define the interfaces for the Linux profile, and detail what is needed.  Topics would include
  items such as:
    * ISA requirements
    * Hardware components
    * Hardware enumeration and identification
    * Boot protocols
    * Firmware update protocols
* There will be a need to document where we are today, and incrementally improve it.
* Produce a draft for consideration by the TSC within the next six months.

## Long-Term Goals
* Define additional profiles that cover use cases such as these:
    * General purpose computing, where hardware and software can both change,
      and configurations are highly variable.
    * Appliance computing, where hardware configuration does not change, but
      software will.
    * Special purpose computing, where hardware and software typically do not
      change once shipped.
* For each new profile, detail the interfaces needed.
* Iterative improvement in functionality required.
* Identify of additional use cases to explore.
* Identify areas for improvements or additions to the ISA.

## History
* Charter proposed: 10 Sep 2020
* Charter revised: 5 Oct 2020
* Charter approved: TBD


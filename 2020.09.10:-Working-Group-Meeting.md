Platform Spec Task Group Agenda: 10 Sep 2020
============================================
* Meeting info: Zoom meeting [0]
* Minutes interspersed: 10 Sep 2020

Old Business:
-------------
1. Everyone okay with zoom?
2. Everyone okay with time and day?

Discussion: For both questions, things seem reasonable for now.  Will monitor and change as needed.

Today's Topics
--------------
1. Rename the spec to Operating System Platform Spec
* Discussion: this topic and the following one overlapped some; there was a lot of terminology used that needed clarification:
	* _Platform_: a collection of hardware and firmware assembled to serve a specific function; examples are a single-board computer, a laptop, or a tablet.  NB: this has been and will likely continue to be used as a synonym for a platform that also has an operating system on it; i.e., a collection of hardware and firmware and an OS, or a collection of only hardware and firmware, are both _platforms_.
	* _Profile_: this seems to have the most ambiguity around it; on some level it is similar to a _use case_, but it also seems to refer to a particular collection of ISA modules.  For simplicity's sake, this group will likely stick to _platform_ and _use cases_ for a platform as a _profile_.
	* My take away from this is we need to get things written down and concrete to ultimately clarify the terminology.
2. Scope of the working group:
	* Proposed charter [1] -- no formal vote was taken, but explanation and clarification were needed, especially given the discussion above.  Parallels were drawn between the SBSA, SBBR and EBBR used in the ARM ecosystem, and indeed the same sorts of problems need to be solved.  For the two items that follow, the consensus seemed to be to focus first on "standard" operating system environments where we know there is significant commonality in their requirements, and then progress to the more specialized use cases such as embedded or RTOSs; subgroups could be set up to tackle these.
	* MMU-platforms only?
	* Bare-metal and RTOS?
3. SBI PMU extension -- deferred to next meeting
4. SBI Reset extension -- deferred to next meeting

Open Floor
----------
1.  Anything?  No.

References
----------
[0] Recording: TBD

[1] https://github.com/ahs3/riscv-platform-specs/blob/housekeeping/osps-charter.md

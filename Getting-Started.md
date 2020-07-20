# Getting Started with Reactive Communications for ASCOM #

We have posted a number of “HowTo” videos on our YouTube channel.

- [Introduction to Reactive Communications for ASCOM][yt-intro]
- [Building Custom Transactions for Reactive ASCOM][yt-trans-intro]
- [Deep Dive Into Creating Transactions][yt-trans-deep]

## Sample Applications ##

The source code contains a pair of sample console applications,
plus a custom communications channel which acts as a hardware simulator.

The console applications demonstrate the two main usage patterns that we have identified. How you use RX Comms will most likely depend on the communications protocol that your device uses. There seems to be two main types.

1. Devices where commands and responses happen in closely coupled pairs, with the response comming immediately or after a very short delay. We call this the _Transactional Model_ and each command and response can be theought of as a single transaction. For this type of protocol, you’ll probably want to focus on understanding the DeviceTransaction class and implementing your own transaction subclasses. You’ll use the ReactiveTransactionProcessor to execute your transactions.

2. Devices where commands may not have a direct response but the device emits notifications in real time, not necessarily in response to a direct command. We call this the _Asynchronous Model_. This type of protocol can actually be great to work with if done well and a reactive programming style is an excellent fit. You’ll probably want to focus on chopping up your input stream into observable sequences and hooking them up to actions, state machines and user interface components.

Both of these applications use the third sample, which is a hardware simulator that was abstracted from the Digital DomeWorks project.
The simulator is wrapped in a communications channel, so all that is required to use it is to:

1. Register the channel type with the ChannelFactory class;
2. Provide the appropriate connection string: "Simulator:Realtime".

The protocol used by Digital DomeWorks is predominantly _Asynchronous Model_, but it does have instances where transactions can be used, so we are able to use it to demonstrate both techniques.

In most cases, there is a continuum between the Transactional and Asynchronous models and most devices will require some elements of both. Rx Comms has you covered, either way.

Whatever approach you adopt, you will also need to understand:

Communications channels (ICommunicationsChannel and SerialCommunicationsChannel)
DeviceEndpoint used for storing channel configuration data.
ChannelFactory for creating channels from connection strings.

Tim Long - Tigra Astronomy, July 2020.

[rx]: https://github.com/dotnet/reactive "Reactive Extensions for .NET"
[ascom]: http://ascom-standards.org "Astronomy Common Object Model"
[nuget]: http://www.nuget.org "NuGet Package Manager"
[license]: https://tigra.mit-license.org "The Tigra Astronomy no-strings free software license"
[yt-sysf]: https://www.youtube.com/watch?v=kloweL2fw7Q "Set Your Software Free: Our philosphy on open source software"
[yt-intro]: https://www.youtube.com/watch?v=2rE6ZsNUWCE&t=8s "Quick start introductory video"
[yt-trans-intro]: https://www.youtube.com/watch?v=QqMK0nu01MI "Basic guide to creating transactions"
[yt-trans-deep]: https://www.youtube.com/watch?v=hV9BzGyiZwc "Deep dive into creating transactions"

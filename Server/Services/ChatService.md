This service provides chatting in the server. There can be several
implementations for this service, however only one of them can be
active at a time. For example, implementations can use an backing
IRC-Server that will provide flood control, channel control,
reliability and external accessibility, people can talk to
others even if not logged into the game.

Chat are divided into channels, each of those are respective to an
determined section of the game chatting capabilities, i.e. trade
chat (+) will be provided by the [[trade channel|TradeChatChannel]].
This is the concept of [[public chat channel|PublicChatChannel]]
because in this type of channels, when one player writes an message
it can possibly, however not forced to, be broadcasted to several other
players, including itself in certain occasions (i.e. announcement channel).

There is also [[private chat channels|PrivateChatChannel]] that provide
messaging capabilities among two players only. One will be the sender
and one will be the receiver. In most situations, messages sent will
not be sent back to the sender. In this type of channel, the message
is guarantee to be received by the other player, if he is not available
[[ChatTargetOfflineServiceException]] will be thrown.

All messages sent in any channel must be logged by [[ChatLoggingService]]
unless it is refused by an [[filter|ChatChannelFilter]].

## Chat ban
If the sender is chat banned and tries to send a message
[[ChatBanActiveChatServiceException]] will be thrown.

## Packets
Messages are received (from the clients) with [[CM_CHAT]] and sent
(to the clients) with [[SM_CHAT]].

# Exceptions
* [[CannotChatToSelfChatServiceException]] if trying to send a private
message to itself
* [[ChatBanActiveChatServiceException]] if sending a message while chat
ban is active
* [[ChatTargetOfflineServiceException]] if chat target is offline
* [[TargetNotFoundChatServiceException]] if chat target is not found

# Official implementations
* [[SimpleChatService]] **Default**
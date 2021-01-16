### Root

* Root
  * App
    * `ServerContainer`
      * `ServerIndex`
         * `ServerIndexItem`
      * `NewServerComponent` (modal)
    * (Main Content, z-index 1)
    * `UserSettingsContainer` (z-index 2)
      * `DropdownComponent`
      * `UserSettingComponent`

### Frontend Routes

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`

* `/@me`
  * `ConversationContainer`
    * `ConversationSearchComponent` - (modal)
    * `LinksComponent` (When nesting a container - consider the flow of information)
    * `ConversationIndex`
      * `ConversationIndexItem`
  * `FriendsContainer`
    * `FriendsNav` - (Does not re-route to a new URL)
      * `FriendsNavIndexItem`   
        * `FriendsIndex`
          * `FriendsIndexItem`
        * `AddUserContainer`
          * `AddUserForm` (modal)

* `/@me/:conversation_id`
  * `MessageContainer`
     * `MessageIndex`
       * `MessageIndexItem`
     * `MessageForm`

 * `/servers/:server_id/channels/:channel_id`
   * `ChannelContainer`
     * `ServerSettingsComponent` 
       * `DropdownComponent`
         * `EditServerForm`(modal)
         * `CreateChannelForm`(modal)
         * `CreateCategoryForm`(modal)
         * `AddUserContainer`
           * `AddUserForm`(modal)
     * `ChannelIndex`
       * `ChannelIndexItem`
         * `CreateChannelForm`(modal)
         * `EditChannelForm`(modal)
     * `MessageContainer`
       * `MessageIndex`
         * `MessageIndexItem`
       * `MessageForm`
     * `SubscriptionContainer`
       * `SubscriptionIndex`
         * `SubscriptionIndexItem`

* `/@me/:conversationId`
  * `ConversationContainer`
    * `ConversationIndex`
      * `ConversationIndexItem`
    * `MessageIndex`
      * `MessageIndexItem`
        * `MessageForm`

* `/discovery`
  * redirect to https://disboard.org/servers




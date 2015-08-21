# Quests

## Overview

The quests module in Snipe server core has a fairly large set of features. Parts of these are moved into the user quests and chains subclasses (all of the actual logic for quest progress and completion) and will be discussed there. This article describes the basics of quest structure. The quests block is located in the center menu on the right. It has three items - quests, quest counter types and quest condition types. The quests link actually leads to the quest chains list page.

Each quest in the project has to be in a quest chain. Quest chain is a linear chain of quests with a starting quest and finishing quest. Player progress in a quest chain is stored in user quests block, as well as current quest progress. There is no limit to the amount of quests in a chain or chains on a server. When the player completes the finishing quest the chain is also completed.

Each quest has a number of parameters that are grouped into four blocks titled requires, vars, checks and results. The first group lists quest requirements. The second group lists local quest variables. The third group is called checks and contains a list of things that need to checked for successful quest completion. The fourth group contains the quest completion results - different rewards and opening new quests up. All four parameter groups can be customized for your project - you can register new parameter types through a special API in the editor.

There is a checker for common quest errors available in the editor. It checks for things like broken quest links, links to non-existing items and such. It is recommended to run it once in awhile.

## Quest chains

The quest chain is a collection of quests. The basic quest chain has a beginning and an end. There are a couple of important chain parameters that can only be set on chain creation. The chain can be a collection of daily quests. At the start of each day (server time) the server will select a random quest out of each daily quests chain and will allow every user to receive and complete it. You cannot change the "daily" flag after the chain is created. The next three flags do not have any meaning for daily quest chains.

The second flag that can only be set on creation is "tutorial" flag. This is currently unused in the core.

The third flag is called "Gives badge" and is used to mark the chain as the chain that gives badges to user. The quests in the chains marked with this flag will be added to the badges structures on the server. The idea here is to use texts for these quests as badge descriptions.

The fourth flag can be changed later and it sets the quest chain as repeatable. You can set the repeat timeout in the chain parameters. 

Another thing worth mentioning is chain parent. You can set it in chain parameters and setting it will require the user to complete the parent chain before he or she can start this chain.

### Editor

The editor module for quest chains is called `snipe.edit.modules.ChainsEditCore` and it provides the functionality to extend the chain parameters with custom ones editable through the editor. There are two methods: `registerParams()` and `registerParamsDaily()`. Both do the same thing but, as you might have guessed, one method is for usual quest chains, the other one is for daily ones. These methods accept a list of form inputs and a list of update chain action parameters.

Here's the example:
```
server.coreChainsModule.registerParamsDaily([
  { title: "Min level", name: "minLevel", isParam: true },
  { title: "Max level", name: "maxLevel", isParam: true },
  ],
  [ 'minLevel', 'maxLevel' ]);
```

## Quests

Each quest has a number of parameters that are grouped into four blocks titled requires, vars, checks and results. The first group lists the quest requirements - what conditions need to be met before player can receive that quest. It can be user attribute or user variable. The second group called vars lists local quest variables. They are initialized with a specified value and can be modified with quest triggers. The third group is called checks and contains a list of things that need to checked for successful quest completion, such as quest variable values, user attributes, etc. The fourth group contains the quest completion results - different rewards and opening new quests up. 

The sub-sections for parameter groups show how they can be customized with new parameter types through the editor and slave server API.

### Requirements

The core quest requirements contain two items - user attributes and user variables. This can be extended using the `snipe.edit.modules.QuestsEditCore` method `registerParam()`. This method will be used for all four groups of quest parameters. Let's take a look at the example:
```
server.coreQuestsModule.registerParam({
  group: 'requires',
  type: 'daysSinceLastLogin',
  name: 'days since last login',
  printRow: function(row: { operand: String, value: Int }) {
    p("Days since last login " + row.operand + " " + row.value);
    },
  addInputs: [
    server.coreQuestsModule.operands(),
    { title: "Value", name: "value" },
    ],
  editInputs: function(p: Dynamic) {
    return [
      server.coreQuestsModule.operands(p.operand),
      { title: "Value", name: "value", value: p.value },
      ];
    },
  params: function(vars: Vars, p: Dynamic) {
    p.operand = vars.getString("operand");
    p.value = vars.getInt('value');
    }
  });
```
The object that is given as an argument has everything that is needed to define a new quest parameter - group, name, how to print its value and how to edit it.

For the sake of brevity we assume that the game server client has a client variable "daysSinceLastLogin" that is set each time user logs in. The remaining portion of the code is located in the user quests class of the project that extends the base `snipe.slave.data.UserQuestsCore`. This class provides all the hooks for special quest parameter handling. In this case we will need the `requiresHook()` method. When the server calls `UserChainsCore.canReceiveNext()` for the user chain that is currently on that quest, it will call `requiresHook()` for each non-core quest requirement. If the hook returns true, the user passes that requirement.

Here's the resulting code:
```
class UserQuestsTest extends UserQuestsCore
{
  public function new(srv: ServerClass, u: UserClass, b: Block)
    {
      super(srv, u, b);
    }

  override function requiresHook(r: { type: String, operand: String, value: Int }): Bool
    {
      if (r.type == 'daysSinceLastLogin')
        {
          var val = user.client.getInt('daysSinceLastLogin');
          if ((r.operand == ">=" && val < r.value) ||
              (r.operand == "<=" && val > r.value))
            return false;

          return true;
        }

      return false;
    }
}
```

### Variables

You cannot define any new quest variable types directly but that is not needed. The variables can be one of the following types - user attribute based, user variable based, counter, conditional counter and client variable. Each time the server runs a trigger, it might change the quest variable value. If the value is changed, the code checks for quest completion. The variable values are initialized when the user receives the quest.

#### User attributes and user variables

These variables have initial value taken from the appropriate user attribute or user variable. There are no automatic triggers on user attribute or variable changes, and for that reason their usage is undesirable unless you will track the quest completion on the client and will have a separate client request to complete the quest. The quest completion can have a check for difference between the initial and current value of this variable.

#### Counter

Quest counter variables are integer counters that have a starting value of zero and can be increased through the triggers. Each counter has a type that has to be defined earlier on a separate "Quest counter types" page. The quest trigger handler (`snipe.slave.data.UserQuestsCore.trigger()`) has to be given the string ID of the quest counter type. It will increase or set the counter value and then check for quest completion.

Let's say you've added the number of battles counter type, made a quest that has a counter for player battles, and made a completion check that checks for that counter to equal to three battles. You will need to put this line into the method that handles battle finish:
```
c.user.quests.trigger('counter', { name: 'user.battles' });
```
Each time the player will finish a battle, the trigger will run increasing the counter value. When the counter will equal three, the quest will complete.

#### Conditional counter

The conditional counter behaves like a usual counter except it has a condition attached to it. The counter will only be increased if the given value fulfills the condition. Like the counter types, the condition types have to be created beforehand on a "Quest condition types" page. Conditional counters also have to be registered in the editor to properly edit them and display their values as strings if needed. The registration is done with the `snipe.edit.modules.QuestsEditCore.registerCondCounter()` method.

Let's see the example:
```
server.coreQuestsModule.registerCondCounter(
  {
    type: 'slots.prize',
    printValue: function(row: Dynamic) {
      var res = server.query("SELECT Name FROM SlotsPrizeTypes WHERE ID = " +
        row.condValue);
      if (res.length > 0)
        p(res.next().name);
      else p('??? BUG ???'); 
      },
    inputs: function(condType, p: Dynamic): Array<_BlockFormInput> {
      return [
        { title: condType.condname, name: "condValue", value: p.condValue,
          type: INPUT_SELECT, 
          query: 'SELECT ID AS Value, Name FROM SlotsPrizeTypes ORDER BY Name' },
        ];
      },
  }
  );
```
This example allows selecting the condition value from dropdown list of values instead of inputting the number.

When triggering conditional counter on a server, you will have to supply the value to be checked:
```
c.user.quests.trigger('condCounter',
  { name: 'slots.prize', val: prizeID });
```

#### Client variable

The client variables do not differ that much in behavior from counters, except they can be modified directly by the client. They're intended to be used in tutorials and such. Technically you can use counters in the exact same fashion, providing the client with a handler to change a value for specific variable types but that variant is more prone to errors. You don't have to define a client variable beforehand, just input the string ID of it in the form.

Usage example:
```
  public override function call(client: Client, type: String, params: Params): Dynamic
    {
      var responce = null;
      if (type == "quest.incVar")
        responce = incVar(client, params);
      return responce;
    }

  public function incVar(c: Client, params: Params)
    {
      var name = params.getString('name');
      c.user.quests.trigger('cvar', { name: name });
      return { errorCode: 'ok' };
    }
```

### Checks

checkHook

### Results

resultHook

### Slave server

needs subsections!

canReceiveNext
receiveNext

trigger
triggerHook
receive
complete
completePost
dump
dumpCheckHook
dumpRequiresHook
dumpResultHook


** Prelude
   Weevely is an obfuscated webshell that allows the user to do a lot
   of different tasks that also allows for QoL for the attacker. You
   can access the shell very easily without having to manually create
   get requests.
** Agent Generation
   To create a shell, you need what's called an agent. This agent is
   just a PHP webshell, but with more features. To create the agent,
   you generate it with the following:

   #+BEGIN_SRC
   weevely generate PASSWORD NAME
   #+END_SRC

   Where ~PASSWORD~ and ~NAME~ are a password used to connect to the
   agent and the path of the agent.

** Connecting
   Once you have an agent uploaded to the target system, you can
   connect to the target quite easily using the following:

   #+BEGIN_SRC
   weevely URL PASSWORD
   #+END_SRC

   Where URL is the url to your weevely agent and the password is the
   password that you used to generate the agent.

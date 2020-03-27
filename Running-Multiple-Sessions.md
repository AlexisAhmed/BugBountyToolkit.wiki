You can run multiple sessions/tools on the same container by utilizing the _**exec**_ command.
You can use the _**exec**_ command to deploy more than one session for each container. This can be done by running the following command for every new session:

`docker exec -it <ID> /bin/bash`

## Running multiple sessions with Tmux
[![Video Tutorial](https://www.youtube.com/watch?v=9fIhzGj148Y)](https://www.youtube.com/watch?v=9fIhzGj148Y)

tmux is a terminal multiplexer for Unix-like operating systems. It allows multiple terminal sessions to be accessed simultaneously in a single window. It is useful for running more than one command-line program at the same time. 
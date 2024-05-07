```#include <stdio.h>

#include <string.h>

#include <stddef.h>

#include <sys/types.h>

#include <unistd.h>

#include <sys/wait.h>

#include <stdlib.h>

#include <errno.h>



#define UNDEFINED_FD -2



int	ft_safe(char *s)

{

	int	i;

	

	i = 0;

	while (s && s[i])

	{

		i++;

	}

	return (i);

}



void	format_argv(int ac, char **av)

{

	while (--ac)

	{

		if (strncmp(av[ac], ";", 2) == 0)

			av[ac] = NULL;

	}

}



int	is_pipe(int ac, char **av)

{

	int	i;

	

	i = 0;

	while (av[i] && i < ac)

	{

		if (strncmp(av[i], "|", 2) == 0)

			return (av[i] = NULL, 1);

		i++;

	}

	return (0);

}



int err(char *str)

{

    while (*str)

        write(2, str++, 1);

    return 1;

}



void	execute_cmd(int ac, char **av, char **env, int pipefd[2], int fd_in)

{

	//

	if (pipefd[1] == UNDEFINED_FD)

		pipefd[1] = STDOUT_FILENO;

	if (fd_in == UNDEFINED_FD)

		fd_in = STDIN_FILENO;

	//

	dup2(fd_in, STDIN_FILENO);

	dup2(pipefd[1], STDOUT_FILENO);

	//

	//

	execve(av[0], av, env);

	(void)ac;

	(err("error: cannot execute "), err(av[0]), err("\n"));

	exit(1);

}



size_t	next_cmd(char **av)

{

	size_t	i;



	i = 0;

	while (av[i])

	{

		i++;

	}

	return (i + 1);

}



int	cd_built_in(char **av)

{

	if (!av[1])

        return err("error: cd: bad arguments\n");

    if (chdir(av[1]) == -1)

	{

        return err("error: cd: cannot change directory to "), err(av[1]), err("\n");

	}

	return 0;

}



int	main(int argc, char *argv[], char **env)

{

	size_t	i;

	int		pipefd[2] = {UNDEFINED_FD, UNDEFINED_FD};

	pid_t	pid = UNDEFINED_FD;

	int		fd_in;

	int		status;



	fd_in = UNDEFINED_FD;

	i = 1;

	if (argc == 1)

		return (1);

	format_argv(argc, argv);

	//

	//

	//

	//

	//

	while (i < (size_t)argc && argv[i])

	{

		if (is_pipe(argc, &argv[i]))

			pipe(pipefd);

		else if (strncmp(argv[i], "cd", 3) == 0)

		{

			cd_built_in(&argv[i]);

			i += next_cmd(&argv[i]);

			continue;

		}

		pid = fork();

		if (pid == 0)

			execute_cmd(argc, &argv[i], env, pipefd, fd_in);

		if (pipefd[1] != UNDEFINED_FD)

			(close(pipefd[1]), pipefd[1] = UNDEFINED_FD);

		//

		//

		fd_in = pipefd[0];

		i += next_cmd(&argv[i]);

		if (pid != UNDEFINED_FD)

			waitpid(pid, &status, 0);

	}

	//

	return (status);

}```
```
while true {
	while no event {
		FD_ZERO(writefdset)

		for fd in monitoringfd {
			FD_SET(fd, writefdset)
		}

		if event detected (select/poll/kqueue)
			break
		/*event detection might fail*/
	}

	for fd in monitoringfd {
		if FD_ISSET(fd, writefdset) {
			result = request(socket[fd])

			if result == success
				monitoringfd.erase(fd)
			else
				/* eliminate fd (FD_CLR)*/
			
			break
		}
	}

	for sock in sockets {
		if FD_ISSET(sock, readingfdset) {
			result = receive(sock)

			if result == success {
				sock.process_request()
				monitoringfd.add(sock)
			}
			else
				/* eliminate socket (FD_CLR)*/
			
			break
		}
	}

	for serv in servers {
		if FD_ISSET(serv.fd, readingfdset) {
			socket = accept(serv)

			if socket == success {
				FD_SET(socket, originalreadingfdset)
				sockets.add(socket)
			}
		}
	}
}
```

https://github.com/cclaude42/webserv/blob/master/srcs/server/Cluster.cpp#L60
```cpp
int			n = 0;

while (1)
{
	fd_set		reading_set;
	fd_set		writing_set;
	struct timeval	timeout;
	int				ret = 0;

	while (ret == 0)
	{
		timeout.tv_sec  = 1;
		timeout.tv_usec = 0;
		ft_memcpy(&reading_set, &_fd_set, sizeof(_fd_set));
		FD_ZERO(&writing_set);
		for (std::vector<int>::iterator it = _ready.begin() ; it != _ready.end() ; it++)
			FD_SET(*it, &writing_set);

		std::cout << "\rWaiting on a connection" << dot[n++] << std::flush;
		if (n == 3)
			n = 0;

		ret = select(_max_fd + 1, &reading_set, &writing_set, NULL, &timeout);
	}

	if (ret > 0)
	{
		for (std::vector<int>::iterator it = _ready.begin() ; ret && it != _ready.end() ; it++)
		{
			if (FD_ISSET(*it, &writing_set))
			{
				long	ret = _sockets[*it]->send(*it);

				if (ret == 0)
					_ready.erase(it);
				else if (ret == -1)
				{
					FD_CLR(*it, &_fd_set);
					FD_CLR(*it, &reading_set);
					_sockets.erase(*it);
					_ready.erase(it);
				}

				ret = 0;
				break;
			}
		}

		if (ret)
			std::cout << "\rReceived a connection !   " << std::flush;

		for (std::map<long, Server *>::iterator it = _sockets.begin() ; ret && it != _sockets.end() ; it++)
		{
			long	socket = it->first;

			if (FD_ISSET(socket, &reading_set))
			{
				long	ret = it->second->recv(socket);

				if (ret == 0)
				{
					it->second->process(socket, _config);
					_ready.push_back(socket);
				}
				else if (ret == -1)
				{
					FD_CLR(socket, &_fd_set);
					FD_CLR(socket, &reading_set);
					_sockets.erase(socket);
					it = _sockets.begin();
				}
				ret = 0;
				break;
			}
		}

		for (std::map<long, Server>::iterator it = _servers.begin() ; ret && it != _servers.end() ; it++)
		{
			long	fd = it->first;

			if (FD_ISSET(fd, &reading_set))
			{
				long	socket = it->second.accept();

				if (socket != -1)
				{
					FD_SET(socket, &_fd_set);
					_sockets.insert(std::make_pair(socket, &(it->second)));
					if (socket > _max_fd)
						_max_fd = socket;
				}
				ret = 0;
				break;
			}
		}
	}
	else
	{
		std::cerr << RED << "Problem with select !" << RESET << std::endl;
		for (std::map<long, Server *>::iterator it = _sockets.begin() ; it != _sockets.end() ; it++)
			it->second->close(it->first);
		_sockets.clear();
		_ready.clear();
		FD_ZERO(&_fd_set);
		for (std::map<long, Server>::iterator it = _servers.begin() ; it != _servers.end() ; it++)
			FD_SET(it->first, &_fd_set);
	}

	n = 0;
}
```

https://github.com/Kaydooo/Webserv_42/blob/main/src/ServerManager.cpp#L46
```cpp
fd_set  recv_set_cpy;
fd_set  write_set_cpy;
int     select_ret;

_biggest_fd = 0;
initializeSets();
struct timeval timer;
while (true)
{
	timer.tv_sec = 1;
	timer.tv_usec = 0;
	recv_set_cpy = _recv_fd_pool;
	write_set_cpy = _write_fd_pool;

	if ( (select_ret = select(_biggest_fd + 1, &recv_set_cpy, &write_set_cpy, NULL, &timer)) < 0 )
	{
		Logger::logMsg(RED, CONSOLE_OUTPUT, "webserv: select error %s   Closing ....", strerror(errno));
		exit(1);
		continue ;
	}
	for (int i = 0; i <= _biggest_fd; ++i)
	{
		if (FD_ISSET(i, &recv_set_cpy) && _servers_map.count(i))
			acceptNewConnection(_servers_map.find(i)->second);
		else if (FD_ISSET(i, &recv_set_cpy) && _clients_map.count(i))
			readRequest(i, _clients_map[i]);
		else if (FD_ISSET(i, &write_set_cpy) && _clients_map.count(i))
		{
			int cgi_state = _clients_map[i].response.getCgiState(); // 0->NoCGI 1->CGI write/read to/from script 2-CGI read/write done
			if (cgi_state == 1 && FD_ISSET(_clients_map[i].response._cgi_obj.pipe_in[1], &write_set_cpy))
				sendCgiBody(_clients_map[i], _clients_map[i].response._cgi_obj);
			else if (cgi_state == 1 && FD_ISSET(_clients_map[i].response._cgi_obj.pipe_out[0], &recv_set_cpy))
				readCgiResponse(_clients_map[i], _clients_map[i].response._cgi_obj);
			else if ((cgi_state == 0 || cgi_state == 2)  && FD_ISSET(i, &write_set_cpy))
				sendResponse(i, _clients_map[i]);
		}
	}
	checkTimeout();
}
```

https://github.com/JUNNETWORKS/42-webserv/blob/main/srcs/server/event_loop.cpp#L12
```cpp
while (1) {
	std::vector<FdEventEvent> timeouts = epoll.RetrieveTimeouts();
	for (std::vector<FdEventEvent>::const_iterator it = timeouts.begin();
		it != timeouts.end(); ++it) {
	FdEvent *fde = it->fde;
	unsigned int events = it->events;
	InvokeFdEvent(fde, events, &epoll);
	}

	Result<std::vector<FdEventEvent> > result = epoll.WaitEvents(100);
	if (result.IsErr()) {
	utils::ErrExit("WaitEvents");
	}

	std::vector<FdEventEvent> fdees = result.Ok();
	for (std::vector<FdEventEvent>::const_iterator it = fdees.begin();
		it != fdees.end(); ++it) {
	FdEvent *fde = it->fde;
	unsigned int events = it->events;
	InvokeFdEvent(fde, events, &epoll);
	}
}
```

https://github.com/42-Workmap/webserv/blob/master/srcs/Webserv.cpp#L92
```cpp
int new_events;
struct kevent* curr_event;
while (1)
{
	new_events = kevent(m_kq, &m_change_list[0], m_change_list.size(), m_return_events, 1024, NULL);
	if (new_events == -1)
	{
		error_handling("kevent() error\n");
	}

	m_change_list.clear();
	for (int i = 0; i < new_events; i++)
	{
		curr_event = &m_return_events[i];
		if (curr_event->flags & EV_ERROR)
		{
			std::cout << "error socket deleted" << std::endl;
			deleteFdPool(m_fd_pool[curr_event->ident]);
		}
		else if (curr_event->filter == EVFILT_READ)
		{
			if (m_fd_pool[curr_event->ident]->getFdType() == FD_SERVER)
			{
				int serv_fd = m_fd_pool[curr_event->ident]->getFd();
				int clnt_sock;

				if ((clnt_sock = accept(serv_fd, NULL, NULL)) == -1)
				{
					std::cerr << "accept() error " << std::endl;
					continue ;
				}
				fcntl(clnt_sock, F_SETFL, O_NONBLOCK);
				struct timeval tv;
				tv.tv_sec = 60;
				tv.tv_usec = 0;
				if (setsockopt(clnt_sock, SOL_SOCKET, SO_RCVTIMEO, (struct timeval*)&tv, sizeof(struct timeval)) < 0)
				{
					std::cerr << "setsockop() recv_timeout error" << std::endl;
					continue ;
				}
				if (setsockopt(clnt_sock, SOL_SOCKET, SO_SNDTIMEO, (struct timeval*)&tv, sizeof(struct timeval)) < 0)
				{
					std::cerr << "setsockop() send_timeout error" << std::endl;
					continue ;
				}
				change_events(m_change_list, clnt_sock, EVFILT_READ, EV_ADD | EV_ENABLE, 0, 0, NULL);
				change_events(m_change_list, clnt_sock, EVFILT_WRITE, EV_ADD | EV_ENABLE, 0, 0, NULL);

				Client *clnt = new Client((dynamic_cast<Server *>(m_fd_pool[serv_fd])), clnt_sock);
				m_fd_pool[clnt_sock] = clnt;

			}
			else if (m_fd_pool[curr_event->ident]->getFdType() == FD_CLIENT)
			{
				Client *clnt = dynamic_cast<Client *>(m_fd_pool[curr_event->ident]);
				clnt->setLastTime(call_time());
				char buf[BUFSIZE];
				int n = 1;
				memset(buf, 0, BUFSIZE);
				if ((n = recv(curr_event->ident, buf, BUFSIZE-1, 0)) == -1)
				{
					deleteFdPool(m_fd_pool[curr_event->ident]);
					continue ;
				}
				if (n == 0)
				{
					deleteFdPool(m_fd_pool[curr_event->ident]);
				}
				else if (n > 0)
				{
					buf[n] = '\0';
					clnt->appendOrigin(buf);
					if(clnt->getCStatus() == REQUEST_RECEIVING && clnt->parseRequest())
					{
						clnt->setCStatus(MAKE_RESPONSE);
						clnt->makeResponse();
					}
				}
			}
			else if (m_fd_pool[curr_event->ident]->getFdType() == FD_RESOURCE)
			{
				Resource *rsc = dynamic_cast<Resource *>(m_fd_pool[curr_event->ident]);
				e_rsc_status ret = rsc->isReady();
				if (ret == READY)
				{
					char buff[BUFSIZE];
					unsigned long n = 0;
					memset(buff, 0, BUFSIZE);
					if ((n = read(curr_event->ident, buff, BUFSIZE-1)) < 0)
					{
						std::cerr << ("read() error in Resources") << std::endl;
						continue ;
					}
					buff[n] = '\0';
					rsc->getRawData() += buff;
					if (n < BUFSIZE-1)
					{
						rsc->getClient()->setCStatus(FILE_READ_DONE);
						rsc->getClient()->makeResponse();
						deleteFdPool(m_fd_pool[curr_event->ident]);
					}
				}
				else if (ret == CGI_CRASH)
				{
					rsc->getClient()->getResponse().makeErrorResponse(500);
					deleteFdPool(rsc);
				}					
			}
		}
		else if (curr_event->filter == EVFILT_WRITE)
		{
			if (m_fd_pool[curr_event->ident]->getFdType() == FD_CLIENT)
			{
				Client* clnt = dynamic_cast<Client *>(m_fd_pool[curr_event->ident]);
				if (call_time() - clnt->getLastTime() > m_timeout)
				{
					if (clnt->getCStatus() == REQUEST_RECEIVING)
					{
						deleteFdPool(clnt);
						break;
					}
					else
					{
						clnt->getResponse().makeErrorResponse(408);
						clnt->getResponse().setDisconnect(true);
					}
				}
				if (clnt->getCStatus() == MAKE_RESPONSE_DONE)
				{ 
					size_t n;

					Response &rsp = clnt->getResponse();
					n = write(curr_event->ident, rsp.getMessage().c_str(), rsp.getMessage().length());
					if (n < 0)
					{
						std::cerr << "client write() error" << std::endl;
						continue ;
					}
					if (n < rsp.getMessage().length())
					{
						rsp.getMessage().erase(0, n);
					}
					else
					{
						if (rsp.getDisconnect())
							deleteFdPool(clnt);
						else
						{
							clnt->setCStatus(REQUEST_RECEIVING);
							clnt->initRequestandResponse();
						}
					}
				}
			}
			else if (m_fd_pool[curr_event->ident]->getFdType() == FD_RESOURCE)
			{
				Resource* res = dynamic_cast<Resource *>(m_fd_pool[curr_event->ident]);
				size_t n = 0;
				
				n = write(curr_event->ident, res->getRawData().c_str(), (res->getRawData().length()));
				if (n < 0)
				{
					std::cerr << "resource write error" << std::endl;
					continue ;
				}
				if (n < res->getRawData().length())
				{
					res->getRawData().erase(0,n);
				}
				else
				{
					res->getClient()->setCStatus(FILE_WRITE_DONE);
					res->getClient()->makeResponse();
					deleteFdPool(res);
				}
			}
		}
	}
	usleep(5);
}
```
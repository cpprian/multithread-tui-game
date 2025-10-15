FLAGS: 		gcc -o server server.c client_socket.c error_wrapper.c game_manager.c map_handler.c server_socket.c server_util.c thread_util.c -lncursesw

build_server: 
		gcc ${FLAGS} -o server server.c client_socket.c error_wrapper.c game_manager.c map_handler.c server_socket.c server_util.c thread_util.c -lncursesw

build_client:
		gcc ${FLAGS} -o client client.c client_socket.c error_wrapper.c game_manager.c map_handler.c server_socket.c thread_util.c -lncursesw	
https://www.bluetooth.com/wp-content/uploads/Files/Specification/HTML/Core-54/out/en/architecture,-mixing,-and-conventions/controller-error-codes.html

0x02 - Unknown Connection Identifier
```
#0  dev_disconnected (adapter=0xaaaaaacd0d20, addr=0xaaaaaaccb006, reason=2 '\002')                      │
    at src/adapter.c:8527                                                                                │
#1  0x0000aaaaaab73784 in disconnected_callback (index=0, length=8, param=0xaaaaaaccb006,                │
    user_data=0xaaaaaacd0d20) at src/adapter.c:9439                                                      │
#2  0x0000aaaaaabc6ce4 in notify_handler (data=0xaaaaaacdf310, user_data=0xfffffffff108)                 │
    at src/shared/mgmt.c:337                                                                             │
#3  0x0000aaaaaabc3aa4 in queue_foreach (queue=0xaaaaaaccb8b0,                                           │
    function=0xaaaaaabc6c24 <notify_handler>, user_data=0xfffffffff108) at src/shared/queue.c:207        │
#4  0x0000aaaaaabc6d80 in process_notify (mgmt=0xaaaaaacca580, event=12, index=0, length=8,              │
    param=0xaaaaaaccb006) at src/shared/mgmt.c:349                                                       │
#5  0x0000aaaaaabc7034 in can_read_data (io=0xaaaaaaccb770, user_data=0xaaaaaacca580)                    │
    at src/shared/mgmt.c:409                                                                             │
#6  0x0000aaaaaac0ecf8 in watch_callback (channel=0xaaaaaaccb7a0, cond=G_IO_IN,                          │
    user_data=0xaaaaaaccb8e0) at src/shared/io-glib.c:157                                                │
#7  0x0000fffff7ec595c in g_main_context_dispatch () from /lib/aarch64-linux-gnu/libglib-2.0.so.0        │
#8  0x0000fffff7f1aebc in ?? () from /lib/aarch64-linux-gnu/libglib-2.0.so.0                             │
#9  0x0000fffff7ec5024 in g_main_loop_run () from /lib/aarch64-linux-gnu/libglib-2.0.so.0                │
#10 0x0000aaaaaac0f434 in mainloop_run () at src/shared/mainloop-glib.c:66                               │
#11 0x0000aaaaaac0fac0 in mainloop_run_with_signal (func=0xaaaaaab3cd20 <signal_callback>,               │
    user_data=0x0) at src/shared/mainloop-notify.c:189                                                   │
#12 0x0000aaaaaab3d40c in main (argc=1, argv=0xfffffffff4f8) at src/main.c:1535      
```
19:41:36:514	734	Check and remove old log files...
19:41:36:515	734	args: -wd 1 -r -1 -mport 4028 -dcoin dcr 
19:41:36:549	734	
19:41:36:582	734	ÉÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍ»
19:41:36:615	734	º                Claymore's Dual GPU Miner - v15.0               º
19:41:36:651	734	º              ETH + DCR/SIA/LBC/PASC/BLAKE2S/KECCAK             º
19:41:36:700	734	º                       Supercharged Edition                     º
19:41:36:750	734	ÈÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍÍ¼
19:41:36:783	734	
19:41:36:784	734	b755 
19:41:37:177	734	You enabled full remote management, but did not specify -mpsw option to protect it by password, please do it, otherwise you can be attacked if you share remote management port to internet! Or use negative -mport value to enable read-only remote management mode, see Readme for details.
19:41:42:277	734	ETH: 1 pool is specified
19:41:42:310	734	Main Ethereum pool is asia.ethash-hub.miningpoolhub.com:20535
19:41:42:343	734	DCR: 0 pool is specified
19:41:42:346	734	Cannot load OpenCL library, AMD cards will be unavailable
19:41:42:558	734	CUDA initializing...

19:41:42:558	734	NVIDIA Cards available: 1 
19:41:42:559	734	CUDA Driver Version/Runtime Version: 8.0/8.0
19:41:42:562	734	GPU #0: GeForce GT 610, 2048 MB available, 1 compute units, capability: 2.1  (pci bus 1:0:0)
19:41:42:562	734	Total cards: 1 
19:41:42:563	734	
All GPUs are 2GB...3GB, miner is completely free in this case, developer fee will not be mined at all.
See Readme for details.

19:41:46:779	734	NVML version: 8.381.65
19:41:46:781	734	NVML: cannot get fan speed, error 3
19:41:48:132	734	SSL: Imported 44 certificates from local storage
19:41:48:399	734	No pool specified for Decred! Ethereum-only mining mode is enabled

19:41:48:606	bac	NVML: cannot get fan speed, error 3
19:41:48:800	734	ETHEREUM-ONLY MINING MODE ENABLED (-mode 1)

19:41:48:586	23b8	ETH: Stratum - connecting to 'asia.ethash-hub.miningpoolhub.com' <13.250.237.92> port 20535 (unsecure)
19:41:48:862	734	ETH: eth-proxy stratum mode
19:41:48:862	734	Watchdog enabled
19:41:48:863	734	Remote management is enabled on port 4028
19:41:48:863	734	

19:41:49:212	23b8	sent: {"worker": "eth1.0", "jsonrpc": "2.0", "params": ["mohammad690.mra96", "m"], "id": 2, "method": "eth_submitLogin"}

19:41:49:212	23b8	ETH: Stratum - Connected (asia.ethash-hub.miningpoolhub.com:20535) (unsecure)
19:41:51:681	bac	NVML: cannot get fan speed, error 3
19:41:51:931	23b8	buf: {"id":null,"method":"mining.notify","params":["7e51","0x2f9349db5fa101c7bc6f15797fa51227f2d0a6ec6f6ef35fe0a01fe7e6a0b165","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:41:51:931	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e51","0x2f9349db5fa101c7bc6f15797fa51227f2d0a6ec6f6ef35fe0a01fe7e6a0b165","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:41:54:748	bac	NVML: cannot get fan speed, error 3
19:41:54:945	23b8	buf: {"id":null,"method":"mining.notify","params":["7e52","0x1fffd7a245cf69224c290912897bfd21f401f3b296267bab33bd9629ef6c2aa3","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:41:54:988	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e52","0x1fffd7a245cf69224c290912897bfd21f401f3b296267bab33bd9629ef6c2aa3","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:41:57:837	bac	NVML: cannot get fan speed, error 3
19:41:57:971	23b8	buf: {"id":null,"method":"mining.notify","params":["7e53","0x758a6cfd856bad80dc495c6afadf206185f78b2ed20137f9b96fe8b63d82e80b","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:41:58:069	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e53","0x758a6cfd856bad80dc495c6afadf206185f78b2ed20137f9b96fe8b63d82e80b","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:42:00:920	bac	NVML: cannot get fan speed, error 3
19:42:00:953	23b8	buf: {"id":null,"method":"mining.notify","params":["7e54","0x4f3893736978a442bb4576af1e0b7ea9ee3947800c39e9567b68d0be4dbc1aa8","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:42:00:987	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e54","0x4f3893736978a442bb4576af1e0b7ea9ee3947800c39e9567b68d0be4dbc1aa8","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:42:03:933	23b8	buf: {"id":null,"method":"mining.notify","params":["7e55","0xd60e2dec2cee9b7ec9b6db567736667111a62852c4da2dcdd6b0f5e228703700","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:42:03:987	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e55","0xd60e2dec2cee9b7ec9b6db567736667111a62852c4da2dcdd6b0f5e228703700","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:42:04:052	bac	NVML: cannot get fan speed, error 3
19:42:04:919	1f24	srv_thr cnt: 1, IP: 127.0.0.1
19:42:04:919	1f24	recv: 51
19:42:04:919	1f24	srv pck: 50
19:42:04:920	1f24	NVML: cannot get fan speed, error 3
19:42:04:920	1f24	srv bs: 0
19:42:04:920	1f24	sent: 157
19:42:06:933	23b8	buf: {"id":null,"method":"mining.notify","params":["7e56","0x6921a112c97de21e472b6c376fb4543f2066ee8fba42408802a7d5da1d7b1016","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:42:07:031	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e56","0x6921a112c97de21e472b6c376fb4543f2066ee8fba42408802a7d5da1d7b1016","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:42:07:131	bac	NVML: cannot get fan speed, error 3
19:42:09:940	23b8	buf: {"id":null,"method":"mining.notify","params":["7e57","0xcf624ae7f218751133eb079cc612f9beba14e33b492aeae125f58b9e061659a8","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:42:10:036	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e57","0xcf624ae7f218751133eb079cc612f9beba14e33b492aeae125f58b9e061659a8","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:42:10:203	bac	NVML: cannot get fan speed, error 3
19:42:12:370	1a8c	em hbt: 24172, fm hbt: 78, 
19:42:12:370	1a8c	watchdog - thread 0 (gpu0), hb time 0
19:42:12:370	1a8c	watchdog - thread 1 (gpu0), hb time 0
19:42:12:934	23b8	buf: {"id":null,"method":"mining.notify","params":["7e58","0xe1c9dee36b74fb16aab9b33efb58f90438bcc0099f9be3ed30246f16d08e7d5d","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:42:13:032	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e58","0xe1c9dee36b74fb16aab9b33efb58f90438bcc0099f9be3ed30246f16d08e7d5d","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:42:13:289	bac	NVML: cannot get fan speed, error 3
19:42:13:357	bac	NVML: cannot get fan speed, error 3
19:42:13:486	bac	GPU0 t=41C fan=0%
19:42:15:620	25b0	srv_thr cnt: 1, IP: 127.0.0.1
19:42:15:620	25b0	recv: 51
19:42:15:620	25b0	srv pck: 50
19:42:15:633	25b0	NVML: cannot get fan speed, error 3
19:42:15:654	25b0	srv bs: 0
19:42:15:654	25b0	sent: 157
19:42:15:945	23b8	buf: {"id":null,"method":"mining.notify","params":["7e59","0x9f3565168314a8e1e4f6a6586e0909bd702dd18026e180f39a6b2fa76b6d4e4c","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:42:16:044	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e59","0x9f3565168314a8e1e4f6a6586e0909bd702dd18026e180f39a6b2fa76b6d4e4c","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:42:16:563	bac	NVML: cannot get fan speed, error 3
19:42:18:917	23b8	buf: {"id":null,"method":"mining.notify","params":["7e5a","0x674e8d8a7f71afd213b5b61da93cb9b32edbbb9acd13d49ef056c7951d6947bb","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:42:19:018	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e5a","0x674e8d8a7f71afd213b5b61da93cb9b32edbbb9acd13d49ef056c7951d6947bb","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:42:19:151	23b8	ETH: Job timeout, disconnect, retry in 20 sec...
19:42:19:654	bac	NVML: cannot get fan speed, error 3
19:42:22:732	bac	NVML: cannot get fan speed, error 3
19:42:25:822	bac	NVML: cannot get fan speed, error 3
19:42:26:303	264c	srv_thr cnt: 1, IP: 127.0.0.1
19:42:26:303	264c	recv: 51
19:42:26:303	264c	srv pck: 50
19:42:26:309	264c	NVML: cannot get fan speed, error 3
19:42:26:336	264c	srv bs: 0
19:42:26:336	264c	sent: 157
19:42:28:900	bac	NVML: cannot get fan speed, error 3
19:42:31:986	bac	NVML: cannot get fan speed, error 3
19:42:35:063	bac	NVML: cannot get fan speed, error 3
19:42:36:999	21d8	srv_thr cnt: 1, IP: 127.0.0.1
19:42:36:999	21d8	recv: 51
19:42:36:999	21d8	srv pck: 50
19:42:41:751	bac	NVML: cannot get fan speed, error 3
19:42:41:794	21d8	NVML: cannot get fan speed, error 3
19:42:41:794	23b8	ETH: Stratum - connecting to 'asia.ethash-hub.miningpoolhub.com' <13.250.237.92> port 20535 (unsecure)
19:42:41:794	21d8	srv bs: 0
19:42:41:795	21d8	sent: 157
19:42:42:156	23b8	sent: {"worker": "eth1.0", "jsonrpc": "2.0", "params": ["mohammad690.mra96", "m"], "id": 2, "method": "eth_submitLogin"}

19:42:42:204	23b8	ETH: Stratum - Connected (asia.ethash-hub.miningpoolhub.com:20535) (unsecure)
19:42:42:393	1a8c	em hbt: 3188, fm hbt: 16, 
19:42:42:393	1a8c	watchdog - thread 0 (gpu0), hb time 16
19:42:42:393	1a8c	watchdog - thread 1 (gpu0), hb time 16
19:42:44:420	23b8	buf: {"id":null,"method":"mining.notify","params":["7e64","0x78e69c1fdc26a7eb1c6dc96d41ba6cfda15cf11c99cfd862c6a6dbd6fa0f1e1d","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:42:44:477	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e64","0x78e69c1fdc26a7eb1c6dc96d41ba6cfda15cf11c99cfd862c6a6dbd6fa0f1e1d","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:42:44:807	bac	NVML: cannot get fan speed, error 3
19:42:47:402	23b8	buf: {"id":null,"method":"mining.notify","params":["7e65","0xcfc4ed88c3c1b7b6e63f7f3767b3d473687ebd060b5e22dc8f6800a3ceaea261","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:42:47:463	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e65","0xcfc4ed88c3c1b7b6e63f7f3767b3d473687ebd060b5e22dc8f6800a3ceaea261","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:42:47:891	bac	NVML: cannot get fan speed, error 3
19:42:47:956	bac	NVML: cannot get fan speed, error 3
19:42:48:087	bac	GPU0 t=42C fan=0%
19:42:50:451	23b8	buf: {"id":null,"method":"mining.notify","params":["7e66","0x0ca2131d7e343dbf11b5f1a3c20bfb73ecee5a4824e12eeafa3fed213e70fb86","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:42:50:549	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e66","0x0ca2131d7e343dbf11b5f1a3c20bfb73ecee5a4824e12eeafa3fed213e70fb86","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:42:51:161	bac	NVML: cannot get fan speed, error 3
19:42:52:424	15d0	srv_thr cnt: 1, IP: 127.0.0.1
19:42:52:424	15d0	recv: 51
19:42:52:424	15d0	srv pck: 50
19:42:53:421	23b8	buf: {"id":null,"method":"mining.notify","params":["7e67","0x089f304e8998b69f418e7fe2aa90fbe0acabd2aaa5951f15fd703ff2d5d7e52d","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:42:57:183	bac	NVML: cannot get fan speed, error 3
19:42:57:248	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e67","0x089f304e8998b69f418e7fe2aa90fbe0acabd2aaa5951f15fd703ff2d5d7e52d","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:42:57:281	15d0	NVML: cannot get fan speed, error 3
19:42:57:259	23b8	buf: {"id":null,"method":"mining.notify","params":["7e68","0xc38a35d95e3bbc0eb963be5fe27f6ebb59d1cef9299a41061f22fa5bc09fd918","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:42:57:291	15d0	srv bs: 0
19:42:57:345	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e68","0xc38a35d95e3bbc0eb963be5fe27f6ebb59d1cef9299a41061f22fa5bc09fd918","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:42:57:291	15d0	sent: 157
19:42:59:416	23b8	buf: {"id":null,"method":"mining.notify","params":["7e69","0x79a152f4ca69cea8073e6d22fe61dedfbc40e6d612e1d13f94ecea7fb8a3c420","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:42:59:471	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e69","0x79a152f4ca69cea8073e6d22fe61dedfbc40e6d612e1d13f94ecea7fb8a3c420","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:00:231	bac	NVML: cannot get fan speed, error 3
19:43:02:408	23b8	buf: {"id":null,"method":"mining.notify","params":["7e6a","0x7def82259d120b876254f2fe4627624486f7a79f1f112170e03f0aec07a73f6b","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:02:436	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e6a","0x7def82259d120b876254f2fe4627624486f7a79f1f112170e03f0aec07a73f6b","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:03:315	bac	NVML: cannot get fan speed, error 3
19:43:05:403	23b8	buf: {"id":null,"method":"mining.notify","params":["7e6b","0x27b4f9e1323b1bff7dfccaa6e98b18aa0b39019f37135c042960b3045c7c37cf","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:05:501	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e6b","0x27b4f9e1323b1bff7dfccaa6e98b18aa0b39019f37135c042960b3045c7c37cf","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:06:399	bac	NVML: cannot get fan speed, error 3
19:43:07:863	1b44	srv_thr cnt: 1, IP: 127.0.0.1
19:43:07:864	1b44	recv: 51
19:43:07:864	1b44	srv pck: 50
19:43:07:871	1b44	NVML: cannot get fan speed, error 3
19:43:07:897	1b44	srv bs: 0
19:43:07:924	1b44	sent: 157
19:43:08:403	23b8	buf: {"id":null,"method":"mining.notify","params":["7e6c","0x1fceff85b3d504fab70857f1bae65abcb463e1f047811a73404c6ded49b3c412","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:08:501	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e6c","0x1fceff85b3d504fab70857f1bae65abcb463e1f047811a73404c6ded49b3c412","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:09:476	bac	NVML: cannot get fan speed, error 3
19:43:11:403	23b8	buf: {"id":null,"method":"mining.notify","params":["7e6d","0x1a205764be33c19552a34ac3c6b9f87cec7ed680683d0300b291b77d7a58ec7f","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:11:855	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e6d","0x1a205764be33c19552a34ac3c6b9f87cec7ed680683d0300b291b77d7a58ec7f","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:11:951	23b8	ETH: Job timeout, disconnect, retry in 20 sec...
19:43:12:416	1a8c	em hbt: 33219, fm hbt: 110, 
19:43:12:416	1a8c	watchdog - thread 0 (gpu0), hb time 31
19:43:12:416	1a8c	watchdog - thread 1 (gpu0), hb time 31
19:43:12:554	bac	NVML: cannot get fan speed, error 3
19:43:15:636	bac	NVML: cannot get fan speed, error 3
19:43:18:557	5b4	srv_thr cnt: 1, IP: 127.0.0.1
19:43:18:557	5b4	recv: 51
19:43:18:557	5b4	srv pck: 50
19:43:18:562	5b4	NVML: cannot get fan speed, error 3
19:43:18:590	5b4	srv bs: 0
19:43:18:590	5b4	sent: 157
19:43:18:720	bac	NVML: cannot get fan speed, error 3
19:43:21:802	bac	NVML: cannot get fan speed, error 3
19:43:21:894	bac	NVML: cannot get fan speed, error 3
19:43:22:041	bac	GPU0 t=43C fan=0%
19:43:25:125	bac	NVML: cannot get fan speed, error 3
19:43:28:195	bac	NVML: cannot get fan speed, error 3
19:43:29:237	1288	srv_thr cnt: 1, IP: 127.0.0.1
19:43:29:237	1288	recv: 51
19:43:29:238	1288	srv pck: 50
19:43:29:270	1288	NVML: cannot get fan speed, error 3
19:43:29:275	1288	srv bs: 0
19:43:29:275	1288	sent: 157
19:43:31:266	bac	NVML: cannot get fan speed, error 3
19:43:32:050	23b8	ETH: Stratum - connecting to 'asia.ethash-hub.miningpoolhub.com' <13.250.237.92> port 20535 (unsecure)
19:43:32:422	23b8	sent: {"worker": "eth1.0", "jsonrpc": "2.0", "params": ["mohammad690.mra96", "m"], "id": 2, "method": "eth_submitLogin"}

19:43:32:462	23b8	ETH: Stratum - Connected (asia.ethash-hub.miningpoolhub.com:20535) (unsecure)
19:43:34:348	bac	NVML: cannot get fan speed, error 3
19:43:34:366	23b8	buf: {"id":null,"method":"mining.notify","params":["7e76","0x54ee21d537e840532f8d2afac788fab9da2f29e79176118bb89c4d434bb4fd41","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:34:408	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e76","0x54ee21d537e840532f8d2afac788fab9da2f29e79176118bb89c4d434bb4fd41","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:34:819	23b8	buf: {"id":null,"method":"mining.notify","params":["7e77","0x83fff6063b235e572fc1816e0f26fea4d1313e019e173f7f556e6cad76c13f1e","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:34:829	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e77","0x83fff6063b235e572fc1816e0f26fea4d1313e019e173f7f556e6cad76c13f1e","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:37:435	bac	NVML: cannot get fan speed, error 3
19:43:37:457	23b8	buf: {"id":null,"method":"mining.notify","params":["7e78","0x60f5c39399a66f853c71f6971d61661174581162be4911fea376a324dbf8e97e","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:37:538	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e78","0x60f5c39399a66f853c71f6971d61661174581162be4911fea376a324dbf8e97e","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:39:927	ca8	srv_thr cnt: 1, IP: 127.0.0.1
19:43:39:927	ca8	recv: 51
19:43:39:927	ca8	srv pck: 50
19:43:39:958	ca8	NVML: cannot get fan speed, error 3
19:43:39:975	ca8	srv bs: 0
19:43:39:975	ca8	sent: 157
19:43:40:446	23b8	buf: {"id":null,"method":"mining.notify","params":["7e79","0xab7ba7790e67e8ca74f408a65cbae80781bc4ea7755db273ad2190f8fefea77f","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:40:542	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e79","0xab7ba7790e67e8ca74f408a65cbae80781bc4ea7755db273ad2190f8fefea77f","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:40:591	bac	NVML: cannot get fan speed, error 3
19:43:42:440	1a8c	em hbt: 10421, fm hbt: 93, 
19:43:42:440	1a8c	watchdog - thread 0 (gpu0), hb time 46
19:43:42:440	1a8c	watchdog - thread 1 (gpu0), hb time 46
19:43:43:643	bac	NVML: cannot get fan speed, error 3
19:43:43:958	23b8	buf: {"id":null,"method":"mining.notify","params":["7e7a","0x584f97856a6267e8ee72f38151af24197e3ff6530259fcc211e8ecee4784ef02","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:44:057	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e7a","0x584f97856a6267e8ee72f38151af24197e3ff6530259fcc211e8ecee4784ef02","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:46:451	23b8	buf: {"id":null,"method":"mining.notify","params":["7e7b","0x34de02ce616edce4c6eb0597911a5066d517b184857b440d54220b14fdc23e2b","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:46:563	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e7b","0x34de02ce616edce4c6eb0597911a5066d517b184857b440d54220b14fdc23e2b","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:46:723	bac	NVML: cannot get fan speed, error 3
19:43:49:434	23b8	buf: {"id":null,"method":"mining.notify","params":["7e7c","0x22ac685a6066f8135948a93d13e1ab52316638a15bec9fce18b2be9b916a92b7","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:49:548	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e7c","0x22ac685a6066f8135948a93d13e1ab52316638a15bec9fce18b2be9b916a92b7","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:49:805	bac	NVML: cannot get fan speed, error 3
19:43:50:008	23b8	buf: {"id":null,"method":"mining.notify","params":["7e7d","0x9918dff29c9a5f8b9364e157527dc68fb22f40106d64c760a81698cb4e747209","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}
{"id":null,"method":"mining.notify","params":["7e7e","0x63e60989b61523965742b3397d71d5d3f4f29ba1e49b7ce53593c6c9d485d230","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:50:104	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e7d","0x9918dff29c9a5f8b9364e157527dc68fb22f40106d64c760a81698cb4e747209","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:50:137	23b8	remove first packet 267
19:43:50:234	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e7e","0x63e60989b61523965742b3397d71d5d3f4f29ba1e49b7ce53593c6c9d485d230","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:50:619	6d0	srv_thr cnt: 1, IP: 127.0.0.1
19:43:50:619	6d0	recv: 51
19:43:50:619	6d0	srv pck: 50
19:43:50:639	6d0	NVML: cannot get fan speed, error 3
19:43:50:655	6d0	srv bs: 0
19:43:50:656	6d0	sent: 157
19:43:52:724	23b8	buf: {"id":null,"method":"mining.notify","params":["7e7f","0x75889cf642736b0943fc88930de5a8e30c91450f109a4a180e78c96796603f5e","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:52:821	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e7f","0x75889cf642736b0943fc88930de5a8e30c91450f109a4a180e78c96796603f5e","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:52:892	bac	NVML: cannot get fan speed, error 3
19:43:52:969	bac	NVML: cannot get fan speed, error 3
19:43:53:106	bac	GPU0 t=42C fan=0%
19:43:53:648	23b8	buf: {"id":null,"method":"mining.notify","params":["7e80","0xf6153ecf506415f0ef80c88f0da3160e0cf2d66531250a3fdd96279a1b9a51d2","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:53:746	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e80","0xf6153ecf506415f0ef80c88f0da3160e0cf2d66531250a3fdd96279a1b9a51d2","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:43:53:874	23b8	ETH: Job timeout, disconnect, retry in 20 sec...
19:43:56:182	bac	NVML: cannot get fan speed, error 3
19:43:59:261	bac	NVML: cannot get fan speed, error 3
19:44:01:293	1fc8	srv_thr cnt: 1, IP: 127.0.0.1
19:44:01:293	1fc8	recv: 51
19:44:01:293	1fc8	srv pck: 50
19:44:01:311	1fc8	NVML: cannot get fan speed, error 3
19:44:01:326	1fc8	srv bs: 0
19:44:01:326	1fc8	sent: 157
19:44:02:334	bac	NVML: cannot get fan speed, error 3
19:44:05:438	bac	NVML: cannot get fan speed, error 3
19:44:08:522	bac	NVML: cannot get fan speed, error 3
19:44:11:604	bac	NVML: cannot get fan speed, error 3
19:44:11:999	22b8	srv_thr cnt: 1, IP: 127.0.0.1
19:44:11:999	22b8	recv: 51
19:44:12:463	1a8c	em hbt: 40453, fm hbt: 16, 
19:44:16:817	bac	NVML: cannot get fan speed, error 3
19:44:16:725	22b8	srv pck: 50
19:44:16:725	1a8c	watchdog - thread 0 (gpu0), hb time 47
19:44:16:755	23b8	ETH: Stratum - connecting to 'asia.ethash-hub.miningpoolhub.com' <13.250.237.92> port 20535 (unsecure)
19:44:16:854	22b8	NVML: cannot get fan speed, error 3
19:44:16:849	1a8c	watchdog - thread 1 (gpu0), hb time 47
19:44:16:882	22b8	srv bs: 0
19:44:16:882	22b8	sent: 157
19:44:17:220	23b8	sent: {"worker": "eth1.0", "jsonrpc": "2.0", "params": ["mohammad690.mra96", "m"], "id": 2, "method": "eth_submitLogin"}

19:44:17:261	23b8	ETH: Stratum - Connected (asia.ethash-hub.miningpoolhub.com:20535) (unsecure)
19:44:18:123	23b8	buf: {"id":null,"method":"mining.notify","params":["7e8c","0xf3e07e6654cefb170f65d240d05d7f0bf6ebaad2786e428bfaa4173ea23230ca","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:44:18:166	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e8c","0xf3e07e6654cefb170f65d240d05d7f0bf6ebaad2786e428bfaa4173ea23230ca","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:44:19:902	bac	NVML: cannot get fan speed, error 3
19:44:21:109	23b8	buf: {"id":null,"method":"mining.notify","params":["7e8d","0x54ae7bd9f71c04cdd7d6f423776aed1b33710bc77018da9d7441ea75cc85282f","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:44:21:144	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e8d","0x54ae7bd9f71c04cdd7d6f423776aed1b33710bc77018da9d7441ea75cc85282f","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:44:22:975	bac	NVML: cannot get fan speed, error 3
19:44:24:090	23b8	buf: {"id":null,"method":"mining.notify","params":["7e8e","0xb358628122067709e43ad06af096b94c4b48969236b4ddfd93d36caf23dfa72c","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:44:24:186	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e8e","0xb358628122067709e43ad06af096b94c4b48969236b4ddfd93d36caf23dfa72c","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:44:26:047	bac	NVML: cannot get fan speed, error 3
19:44:26:113	bac	NVML: cannot get fan speed, error 3
19:44:26:242	bac	GPU0 t=43C fan=0%
19:44:27:094	23b8	buf: {"id":null,"method":"mining.notify","params":["7e8f","0x7b3bc92c9cf866c6fc317c801d872c676a3a35b2ef36f3a86413469008023daf","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:44:27:191	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e8f","0x7b3bc92c9cf866c6fc317c801d872c676a3a35b2ef36f3a86413469008023daf","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:44:27:420	2370	srv_thr cnt: 1, IP: 127.0.0.1
19:44:27:420	2370	recv: 51
19:44:27:420	2370	srv pck: 50
19:44:27:421	2370	NVML: cannot get fan speed, error 3
19:44:27:421	2370	srv bs: 0
19:44:27:421	2370	sent: 157
19:44:29:317	bac	NVML: cannot get fan speed, error 3
19:44:30:139	23b8	buf: {"id":null,"method":"mining.notify","params":["7e90","0xcd1d0bff443ad0a0cb5f3dc2fed069f44627be5f9a1469de9d76e43ac549a150","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:44:32:023	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e90","0xcd1d0bff443ad0a0cb5f3dc2fed069f44627be5f9a1469de9d76e43ac549a150","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:44:32:395	bac	NVML: cannot get fan speed, error 3
19:44:33:075	23b8	buf: {"id":null,"method":"mining.notify","params":["7e91","0xcf9edd079ed5cde9269011b66195ea5400de8eb70db9b3fe2877706b0cfaab06","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:44:33:175	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e91","0xcf9edd079ed5cde9269011b66195ea5400de8eb70db9b3fe2877706b0cfaab06","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:44:35:470	bac	NVML: cannot get fan speed, error 3
19:44:36:086	23b8	buf: {"id":null,"method":"mining.notify","params":["7e92","0x8f318152edf552f7316b0748219b52f4256787153261b4fbb596e8a1819e94f8","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:44:36:184	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e92","0x8f318152edf552f7316b0748219b52f4256787153261b4fbb596e8a1819e94f8","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:44:38:117	14dc	srv_thr cnt: 1, IP: 127.0.0.1
19:44:38:117	14dc	recv: 51
19:44:38:117	14dc	srv pck: 50
19:44:38:124	14dc	NVML: cannot get fan speed, error 3
19:44:38:150	14dc	srv bs: 0
19:44:38:150	14dc	sent: 157
19:44:38:543	bac	NVML: cannot get fan speed, error 3
19:44:39:097	23b8	buf: {"id":null,"method":"mining.notify","params":["7e93","0x37819447a761ccab107e53008d6b6ad42710938d9bb66ddcc10e84bef85f89e9","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:44:39:232	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e93","0x37819447a761ccab107e53008d6b6ad42710938d9bb66ddcc10e84bef85f89e9","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:44:39:504	23b8	buf: {"id":null,"method":"mining.notify","params":["7e94","0x13fa8da44b2b9beac817a8348df540e2383f71a3b54328b3f95ed2e3fcfd88ae","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}
{"id":null,"method":"mining.notify","params":["7e95","0xa7227ab3d070a62aceb3f1c88f7cef632bf45b78f2b20184c02716cc6ac95771","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:44:39:601	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e94","0x13fa8da44b2b9beac817a8348df540e2383f71a3b54328b3f95ed2e3fcfd88ae","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:44:39:634	23b8	remove first packet 267
19:44:39:739	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e95","0xa7227ab3d070a62aceb3f1c88f7cef632bf45b78f2b20184c02716cc6ac95771","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:44:41:618	bac	NVML: cannot get fan speed, error 3
19:44:42:262	23b8	buf: {"id":null,"method":"mining.notify","params":["7e96","0x30879f41b6204f16821710990cbcd591a5665a06234ef77f64a1fe51018736c6","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:44:42:359	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e96","0x30879f41b6204f16821710990cbcd591a5665a06234ef77f64a1fe51018736c6","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:44:42:488	23b8	ETH: Job timeout, disconnect, retry in 20 sec...
19:44:44:686	bac	NVML: cannot get fan speed, error 3
19:44:46:906	1a8c	em hbt: 32969, fm hbt: 62, 
19:44:46:906	1a8c	watchdog - thread 0 (gpu0), hb time 0
19:44:46:906	1a8c	watchdog - thread 1 (gpu0), hb time 0
19:44:47:778	bac	NVML: cannot get fan speed, error 3
19:44:48:028	9b4	srv_thr cnt: 1, IP: 127.0.0.1
19:44:48:029	9b4	recv: 51
19:44:48:029	9b4	srv pck: 50
19:44:48:030	9b4	NVML: cannot get fan speed, error 3
19:44:48:030	9b4	srv bs: 0
19:44:48:031	9b4	sent: 157
19:44:50:861	bac	NVML: cannot get fan speed, error 3
19:44:53:889	bac	NVML: cannot get fan speed, error 3
19:44:56:941	bac	NVML: cannot get fan speed, error 3
19:44:56:974	bac	NVML: cannot get fan speed, error 3
19:44:57:040	bac	GPU0 t=43C fan=0%
19:44:58:288	24f0	srv_thr cnt: 1, IP: 127.0.0.1
19:44:58:288	24f0	recv: 51
19:44:58:288	24f0	srv pck: 50
19:44:58:289	24f0	NVML: cannot get fan speed, error 3
19:44:58:289	24f0	srv bs: 0
19:44:58:289	24f0	sent: 157
19:45:00:103	bac	NVML: cannot get fan speed, error 3
19:45:02:599	23b8	ETH: Stratum - connecting to 'asia.ethash-hub.miningpoolhub.com' <13.250.237.92> port 20535 (unsecure)
19:45:02:954	23b8	sent: {"worker": "eth1.0", "jsonrpc": "2.0", "params": ["mohammad690.mra96", "m"], "id": 2, "method": "eth_submitLogin"}

19:45:02:995	23b8	ETH: Stratum - Connected (asia.ethash-hub.miningpoolhub.com:20535) (unsecure)
19:45:03:167	bac	NVML: cannot get fan speed, error 3
19:45:04:667	23b8	buf: {"id":null,"method":"mining.notify","params":["7e9f","0x64d8bdc98e3f6fd7ad5c0e4e761099e3ef300acc5c4d79462e445d080a351375","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:04:675	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7e9f","0x64d8bdc98e3f6fd7ad5c0e4e761099e3ef300acc5c4d79462e445d080a351375","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:06:250	bac	NVML: cannot get fan speed, error 3
19:45:07:668	23b8	buf: {"id":null,"method":"mining.notify","params":["7ea0","0xd0ea159e4d45b3d2b0df754a90dee91b8f0ddd0151928b7ebace60ff4a9a495b","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:07:715	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7ea0","0xd0ea159e4d45b3d2b0df754a90dee91b8f0ddd0151928b7ebace60ff4a9a495b","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:08:996	2080	srv_thr cnt: 1, IP: 127.0.0.1
19:45:08:996	2080	recv: 51
19:45:08:996	2080	srv pck: 50
19:45:09:009	2080	NVML: cannot get fan speed, error 3
19:45:09:029	2080	srv bs: 0
19:45:09:029	2080	sent: 157
19:45:09:324	bac	NVML: cannot get fan speed, error 3
19:45:10:669	23b8	buf: {"id":null,"method":"mining.notify","params":["7ea1","0xd9d57684fa5e115151ac2188f40e8418a4ab0601591b2f81a45fd0ea67e78d48","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:10:704	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7ea1","0xd9d57684fa5e115151ac2188f40e8418a4ab0601591b2f81a45fd0ea67e78d48","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:12:401	bac	NVML: cannot get fan speed, error 3
19:45:13:594	23b8	buf: {"id":null,"method":"mining.notify","params":["7ea2","0xca43fb93cd82b88a10c38db4366d55cbe8651ab498ad423f024a5d561494bd34","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:13:634	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7ea2","0xca43fb93cd82b88a10c38db4366d55cbe8651ab498ad423f024a5d561494bd34","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:14:009	23b8	buf: {"id":null,"method":"mining.notify","params":["7ea3","0x876fea44539648847b179523cd6ee68893dfd13af77a9c4e5904dc90ff93596b","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:14:031	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7ea3","0x876fea44539648847b179523cd6ee68893dfd13af77a9c4e5904dc90ff93596b","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:15:481	bac	NVML: cannot get fan speed, error 3
19:45:16:669	23b8	buf: {"id":null,"method":"mining.notify","params":["7ea4","0x29a2e8111bad834ddaeb9f0ff9dc41217ea98819a95b5bbf58694710ccb05e0b","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:16:716	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7ea4","0x29a2e8111bad834ddaeb9f0ff9dc41217ea98819a95b5bbf58694710ccb05e0b","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:16:931	1a8c	em hbt: 14406, fm hbt: 78, 
19:45:16:931	1a8c	watchdog - thread 0 (gpu0), hb time 15
19:45:16:931	1a8c	watchdog - thread 1 (gpu0), hb time 15
19:45:18:566	bac	NVML: cannot get fan speed, error 3
19:45:19:200	23b8	buf: {"id":null,"method":"mining.notify","params":["7ea5","0xf385b812c5f954283871c7cd013b4325d95fe1ad4ead1a2c09a032471fd14577","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:19:223	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7ea5","0xf385b812c5f954283871c7cd013b4325d95fe1ad4ead1a2c09a032471fd14577","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:19:686	23b8	buf: {"id":null,"method":"mining.notify","params":["7ea6","0x3701b4c7fad5dec7a674facd67f680eacf9135ae0ed7754413247c2f9fd2644e","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:19:689	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7ea6","0x3701b4c7fad5dec7a674facd67f680eacf9135ae0ed7754413247c2f9fd2644e","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:19:689	c98	srv_thr cnt: 1, IP: 127.0.0.1
19:45:19:690	c98	recv: 51
19:45:19:690	c98	srv pck: 50
19:45:19:711	c98	NVML: cannot get fan speed, error 3
19:45:19:711	c98	srv bs: 0
19:45:19:711	c98	sent: 157
19:45:21:637	bac	NVML: cannot get fan speed, error 3
19:45:22:287	23b8	buf: {"id":null,"method":"mining.notify","params":["7ea7","0xaba8a47665f9c95e0ccec32e7823ea796c63acb523f27618fc9fd26ccbe5f2f6","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:22:319	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7ea7","0xaba8a47665f9c95e0ccec32e7823ea796c63acb523f27618fc9fd26ccbe5f2f6","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:24:706	bac	NVML: cannot get fan speed, error 3
19:45:25:280	23b8	buf: {"id":null,"method":"mining.notify","params":["7ea8","0x830c83c87765cddc9113f8041ffc83cbc423d19ddf82c5a483323cb6681b1b81","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:25:330	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7ea8","0x830c83c87765cddc9113f8041ffc83cbc423d19ddf82c5a483323cb6681b1b81","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:25:459	23b8	ETH: Job timeout, disconnect, retry in 20 sec...
19:45:27:777	bac	NVML: cannot get fan speed, error 3
19:45:27:842	bac	NVML: cannot get fan speed, error 3
19:45:27:975	bac	GPU0 t=43C fan=0%
19:45:30:363	1ec4	srv_thr cnt: 1, IP: 127.0.0.1
19:45:30:363	1ec4	recv: 51
19:45:30:363	1ec4	srv pck: 50
19:45:30:364	1ec4	NVML: cannot get fan speed, error 3
19:45:30:364	1ec4	srv bs: 0
19:45:30:364	1ec4	sent: 157
19:45:31:073	bac	NVML: cannot get fan speed, error 3
19:45:34:156	bac	NVML: cannot get fan speed, error 3
19:45:37:235	bac	NVML: cannot get fan speed, error 3
19:45:40:303	bac	NVML: cannot get fan speed, error 3
19:45:41:049	1dd4	srv_thr cnt: 1, IP: 127.0.0.1
19:45:41:049	1dd4	recv: 51
19:45:41:049	1dd4	srv pck: 50
19:45:41:059	1dd4	NVML: cannot get fan speed, error 3
19:45:41:082	1dd4	srv bs: 0
19:45:41:082	1dd4	sent: 157
19:45:43:377	bac	NVML: cannot get fan speed, error 3
19:45:45:559	23b8	ETH: Stratum - connecting to 'asia.ethash-hub.miningpoolhub.com' <13.250.237.92> port 20535 (unsecure)
19:45:45:916	23b8	sent: {"worker": "eth1.0", "jsonrpc": "2.0", "params": ["mohammad690.mra96", "m"], "id": 2, "method": "eth_submitLogin"}

19:45:45:918	23b8	ETH: Stratum - Connected (asia.ethash-hub.miningpoolhub.com:20535) (unsecure)
19:45:46:475	bac	NVML: cannot get fan speed, error 3
19:45:46:953	1a8c	em hbt: 1422, fm hbt: 47, 
19:45:46:953	1a8c	watchdog - thread 0 (gpu0), hb time 31
19:45:46:953	1a8c	watchdog - thread 1 (gpu0), hb time 31
19:45:48:627	23b8	buf: {"id":null,"method":"mining.notify","params":["7eb4","0x639cf1bd4a56bb9ccc7b303bd0d0ca58dc4472201b0d01c02cdedb7a43a09ecf","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:48:660	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7eb4","0x639cf1bd4a56bb9ccc7b303bd0d0ca58dc4472201b0d01c02cdedb7a43a09ecf","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:49:556	bac	NVML: cannot get fan speed, error 3
19:45:51:600	23b8	buf: {"id":null,"method":"mining.notify","params":["7eb5","0x04d609f4917dd9bb9f29707f2f0e72b4a81f1b59a12f666725203ade9056102a","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:51:612	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7eb5","0x04d609f4917dd9bb9f29707f2f0e72b4a81f1b59a12f666725203ade9056102a","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:51:741	2690	srv_thr cnt: 1, IP: 127.0.0.1
19:45:51:741	2690	recv: 51
19:45:51:741	2690	srv pck: 50
19:45:51:750	2690	NVML: cannot get fan speed, error 3
19:45:51:774	2690	srv bs: 0
19:45:51:774	2690	sent: 157
19:45:52:634	bac	NVML: cannot get fan speed, error 3
19:45:54:596	23b8	buf: {"id":null,"method":"mining.notify","params":["7eb6","0xfab724ee160842c62b7953cfb4ee8f608cf8629b6c9cd18b5e3b572642786d6a","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:54:641	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7eb6","0xfab724ee160842c62b7953cfb4ee8f608cf8629b6c9cd18b5e3b572642786d6a","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:55:708	bac	NVML: cannot get fan speed, error 3
19:45:55:864	23b8	buf: {"id":null,"method":"mining.notify","params":["7eb7","0xf73fff4b4829df332b486950edde56c835bad7a3c957630d80fb611091d989df","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:55:875	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7eb7","0xf73fff4b4829df332b486950edde56c835bad7a3c957630d80fb611091d989df","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:56:318	23b8	buf: {"id":null,"method":"mining.notify","params":["7eb8","0x0404909ab5dbe85d8debfeb58d4ca089e69453ab98b129975e55f40554a15ecd","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:56:366	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7eb8","0x0404909ab5dbe85d8debfeb58d4ca089e69453ab98b129975e55f40554a15ecd","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:56:822	23b8	buf: {"id":null,"method":"mining.notify","params":["7eb9","0xb678b413d58d2ffaec01ee5c35461a9b249cbff52068672d4b82a490ffb95c8e","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:56:866	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7eb9","0xb678b413d58d2ffaec01ee5c35461a9b249cbff52068672d4b82a490ffb95c8e","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:58:789	bac	NVML: cannot get fan speed, error 3
19:45:58:854	bac	NVML: cannot get fan speed, error 3
19:45:58:983	bac	GPU0 t=44C fan=0%
19:45:58:925	23b8	buf: {"id":null,"method":"mining.notify","params":["7eba","0x57a335c2fd9952aa338c5877bb5def0f4790e52361fbb2bcd8fc0dda7546b91d","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:45:59:048	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7eba","0x57a335c2fd9952aa338c5877bb5def0f4790e52361fbb2bcd8fc0dda7546b91d","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:01:959	23b8	buf: {"id":null,"method":"mining.notify","params":["7ebb","0xd6e90d6ee3ed51c524121afba931e4c3a13bd4baa084dc244ac86015e4555f3c","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:01:970	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7ebb","0xd6e90d6ee3ed51c524121afba931e4c3a13bd4baa084dc244ac86015e4555f3c","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:02:068	bac	NVML: cannot get fan speed, error 3
19:46:02:433	2378	srv_thr cnt: 1, IP: 127.0.0.1
19:46:02:433	2378	recv: 51
19:46:02:433	2378	srv pck: 50
19:46:02:434	2378	NVML: cannot get fan speed, error 3
19:46:02:434	2378	srv bs: 0
19:46:02:434	2378	sent: 157
19:46:04:917	23b8	buf: {"id":null,"method":"mining.notify","params":["7ebc","0x488faee3e407f538f7e38a7bea6bf73cfa3d7cf8a8acf96b3223d1ca54c1cf59","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:04:925	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7ebc","0x488faee3e407f538f7e38a7bea6bf73cfa3d7cf8a8acf96b3223d1ca54c1cf59","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:05:146	bac	NVML: cannot get fan speed, error 3
19:46:07:943	23b8	buf: {"id":null,"method":"mining.notify","params":["7ebd","0x0abbd880a314530e0a0ebe8d387538ccecc6b12ec7c87ddd17f870ecd3784028","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:07:943	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7ebd","0x0abbd880a314530e0a0ebe8d387538ccecc6b12ec7c87ddd17f870ecd3784028","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:07:945	23b8	ETH: Job timeout, disconnect, retry in 20 sec...
19:46:08:211	bac	NVML: cannot get fan speed, error 3
19:46:11:261	bac	NVML: cannot get fan speed, error 3
19:46:13:123	25e4	srv_thr cnt: 1, IP: 127.0.0.1
19:46:13:123	25e4	recv: 51
19:46:13:124	25e4	srv pck: 50
19:46:13:124	25e4	NVML: cannot get fan speed, error 3
19:46:13:151	25e4	srv bs: 0
19:46:13:151	25e4	sent: 157
19:46:14:349	bac	NVML: cannot get fan speed, error 3
19:46:16:977	1a8c	em hbt: 31453, fm hbt: 109, 
19:46:16:977	1a8c	watchdog - thread 0 (gpu0), hb time 47
19:46:16:977	1a8c	watchdog - thread 1 (gpu0), hb time 47
19:46:17:427	bac	NVML: cannot get fan speed, error 3
19:46:20:512	bac	NVML: cannot get fan speed, error 3
19:46:23:593	bac	NVML: cannot get fan speed, error 3
19:46:23:808	1898	srv_thr cnt: 1, IP: 127.0.0.1
19:46:23:808	1898	recv: 51
19:46:23:808	1898	srv pck: 50
19:46:23:809	1898	NVML: cannot get fan speed, error 3
19:46:23:809	1898	srv bs: 0
19:46:23:809	1898	sent: 157
19:46:26:669	bac	NVML: cannot get fan speed, error 3
19:46:27:970	23b8	ETH: Stratum - connecting to 'asia.ethash-hub.miningpoolhub.com' <13.250.237.92> port 20535 (unsecure)
19:46:28:337	23b8	sent: {"worker": "eth1.0", "jsonrpc": "2.0", "params": ["mohammad690.mra96", "m"], "id": 2, "method": "eth_submitLogin"}

19:46:28:357	23b8	ETH: Stratum - Connected (asia.ethash-hub.miningpoolhub.com:20535) (unsecure)
19:46:29:747	bac	NVML: cannot get fan speed, error 3
19:46:29:813	bac	NVML: cannot get fan speed, error 3
19:46:29:948	bac	GPU0 t=44C fan=0%
19:46:29:910	23b8	buf: {"id":null,"method":"mining.notify","params":["7ec6","0xb6d830fc62373a889e66ba4e4ae1636e740988847a81fe3947ba09ecbacd8048","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:30:103	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7ec6","0xb6d830fc62373a889e66ba4e4ae1636e740988847a81fe3947ba09ecbacd8048","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:32:923	23b8	buf: {"id":null,"method":"mining.notify","params":["7ec7","0x091e6c57aaa5764148ec128226b063e6f2e9dd0234cd4a5645455a631e1841e5","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:33:020	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7ec7","0x091e6c57aaa5764148ec128226b063e6f2e9dd0234cd4a5645455a631e1841e5","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:33:060	bac	NVML: cannot get fan speed, error 3
19:46:34:507	1540	srv_thr cnt: 1, IP: 127.0.0.1
19:46:34:507	1540	recv: 51
19:46:34:507	1540	srv pck: 50
19:46:34:533	1540	NVML: cannot get fan speed, error 3
19:46:34:541	1540	srv bs: 0
19:46:34:541	1540	sent: 157
19:46:35:952	23b8	buf: {"id":null,"method":"mining.notify","params":["7ec8","0xd992fe191658dd91a9040a8ef3532a4291e2d7afac1363b454bb4311597b185c","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:36:053	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7ec8","0xd992fe191658dd91a9040a8ef3532a4291e2d7afac1363b454bb4311597b185c","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:36:097	bac	NVML: cannot get fan speed, error 3
19:46:38:937	23b8	buf: {"id":null,"method":"mining.notify","params":["7ec9","0xe37f3907013cf83cfd78f364a88fd648ed411a3cef47759e5181ce237c5d6919","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:39:034	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7ec9","0xe37f3907013cf83cfd78f364a88fd648ed411a3cef47759e5181ce237c5d6919","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:39:148	bac	NVML: cannot get fan speed, error 3
19:46:40:220	23b8	buf: {"id":null,"method":"mining.notify","params":["7eca","0xc5fc5caaad22ed582dbf86de9b17d5ae46883d2056ed0a6ee31a350e5cd248e0","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}
{"id":null,"method":"mining.notify","params":["7ecb","0x6cf4d2cc98c779ab3af8069727dcede935a01cbba1184601595eb32cff8c1897","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:40:319	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7eca","0xc5fc5caaad22ed582dbf86de9b17d5ae46883d2056ed0a6ee31a350e5cd248e0","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:40:351	23b8	remove first packet 267
19:46:40:447	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7ecb","0x6cf4d2cc98c779ab3af8069727dcede935a01cbba1184601595eb32cff8c1897","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:42:243	bac	NVML: cannot get fan speed, error 3
19:46:42:327	23b8	buf: {"id":null,"method":"mining.notify","params":["7ecc","0x0b8b72015c4a2c5d804525c5a60481e607448fe08ac60a053b20225235d8006d","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:42:351	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7ecc","0x0b8b72015c4a2c5d804525c5a60481e607448fe08ac60a053b20225235d8006d","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:45:175	2680	srv_thr cnt: 1, IP: 127.0.0.1
19:46:45:175	2680	recv: 51
19:46:45:175	2680	srv pck: 50
19:46:45:176	2680	NVML: cannot get fan speed, error 3
19:46:45:176	2680	srv bs: 0
19:46:45:176	2680	sent: 157
19:46:45:316	bac	NVML: cannot get fan speed, error 3
19:46:45:545	23b8	buf: {"id":null,"method":"mining.notify","params":["7ecd","0x77c3611071f509b5d1640dd8b135621505dbd8e155665b2f9c4d4dec41343038","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:45:586	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7ecd","0x77c3611071f509b5d1640dd8b135621505dbd8e155665b2f9c4d4dec41343038","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:46:244	23b8	buf: {"id":null,"method":"mining.notify","params":["7ece","0x4118adfe18e9c83397659d1cfb7ac821e12167107cd57a7d9b7fd36665559ea6","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:46:257	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7ece","0x4118adfe18e9c83397659d1cfb7ac821e12167107cd57a7d9b7fd36665559ea6","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:46:720	23b8	buf: {"id":null,"method":"mining.notify","params":["7ecf","0x06ace1a6d0c72f358c982c813525e01305eee857aa7cdca30093ca29b00de997","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:46:769	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7ecf","0x06ace1a6d0c72f358c982c813525e01305eee857aa7cdca30093ca29b00de997","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:47:002	1a8c	em hbt: 19031, fm hbt: 31, 
19:46:47:002	1a8c	watchdog - thread 0 (gpu0), hb time 47
19:46:47:002	1a8c	watchdog - thread 1 (gpu0), hb time 47
19:46:48:404	bac	NVML: cannot get fan speed, error 3
19:46:48:751	23b8	buf: {"id":null,"method":"mining.notify","params":["7ed0","0xb6ead20a4f22479075205e91d46ea37120af34ca04d2471adb23955ead70c55c","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:48:836	23b8	Received unknown response: {"id":null,"method":"mining.notify","params":["7ed0","0xb6ead20a4f22479075205e91d46ea37120af34ca04d2471adb23955ead70c55c","0xef9b518b8b7d40497e020977df44a34384b40e3ec83972d52a688c1f36a81d7a","0x000000007ffffffe00000007ffffffe00000007ffffffe00000007ffffffe000",true]}

19:46:48:968	23b8	ETH: Job timeout, disconnect, retry in 20 sec...
19:46:51:493	bac	NVML: cannot get fan speed, error 3
19:46:54:567	bac	NVML: cannot get fan speed, error 3
19:46:55:864	266c	srv_thr cnt: 1, IP: 127.0.0.1
19:46:55:864	266c	recv: 51
19:46:55:865	266c	srv pck: 50
19:46:55:870	266c	NVML: cannot get fan speed, error 3
19:46:55:898	266c	srv bs: 0
19:46:55:898	266c	sent: 157
19:46:56:287	148c	NVML: cannot get fan speed, error 3

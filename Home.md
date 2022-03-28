# Install

Download win 64 bit from https://www.rust-lang.org/tools/install

### Run the installer. It will launch a command prompt

	This path will then be added to your PATH environment variable by
	modifying the HKEY_CURRENT_USER/Environment/PATH registry key.

	You can uninstall at any time with rustup self uninstall and
	these changes will be reverted.

	Current installation options:


	   default host triple: x86_64-pc-windows-msvc
		 default toolchain: stable (default)
				   profile: default
	  modify PATH variable: yes

	1) Proceed with installation (default)
	2) Customize installation
	3) Cancel installation

	>1

	info: profile set to 'default'
	info: default host triple is x86_64-pc-windows-msvc
	info: syncing channel updates for 'stable-x86_64-pc-windows-msvc'
	info: latest update on 2022-02-24, rust version 1.59.0 (9d1b2106e 2022-02-23)
	info: downloading component 'cargo'
	info: downloading component 'clippy'
	info: downloading component 'rust-docs'
	 19.4 MiB /  19.4 MiB (100 %)   8.7 MiB/s in  2s ETA:  0s
	info: downloading component 'rust-std'
	 23.7 MiB /  23.7 MiB (100 %)   8.7 MiB/s in  2s ETA:  0s
	info: downloading component 'rustc'
	 55.6 MiB /  55.6 MiB (100 %)   8.3 MiB/s in  6s ETA:  0s
	info: downloading component 'rustfmt'
	info: installing component 'cargo'
	info: installing component 'clippy'
	info: installing component 'rust-docs'
	 19.4 MiB /  19.4 MiB (100 %)   1.8 MiB/s in 18s ETA:  0s
	info: installing component 'rust-std'
	 23.7 MiB /  23.7 MiB (100 %)   7.4 MiB/s in  3s ETA:  0s
	info: installing component 'rustc'
	 55.6 MiB /  55.6 MiB (100 %)   9.2 MiB/s in  6s ETA:  0s
	info: installing component 'rustfmt'
	info: default toolchain set to 'stable-x86_64-pc-windows-msvc'

	  stable-x86_64-pc-windows-msvc installed - rustc 1.59.0 (9d1b2106e 2022-02-23)


	Rust is installed now. Great!

	To get started you may need to restart your current shell.
	This would reload its PATH environment variable to include
	Cargo's bin directory (%USERPROFILE%\.cargo\bin).

	Press the Enter key to continue.



# Verify

	C:\Users\gs>rustc --version
	rustc 1.59.0 (9d1b2106e 2022-02-23)



# Hello World

![image](https://user-images.githubusercontent.com/7769925/160441271-67989838-db6f-4cee-9f57-925c9e7cbd49.png)
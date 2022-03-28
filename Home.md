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



# Cargo

	PS D:\personal\rust-the-book-practice\hello_world> cargo --version
	cargo 1.59.0 (49d8809dc 2022-02-10)

	PS D:\personal\rust-the-book-practice> cargo new hello_cargo
	Created binary (application) `hello_cargo` package

![image](https://user-images.githubusercontent.com/7769925/160453307-0c6399be-a655-4e6f-afce-ec0ba5036e6c.png)

	PS D:\personal\rust-the-book-practice\hello_cargo> cargo build
		Compiling hello_cargo v0.1.0 (D:\personal\rust-the-book-practice\hello_cargo)
		 Finished dev [unoptimized + debuginfo] target(s) in 2.57s

![image](https://user-images.githubusercontent.com/7769925/160456064-08896224-2700-442b-a338-e80c319211ac.png)


	PS D:\personal\rust-the-book-practice\hello_cargo> .\target\debug\hello_cargo.exe
	Hello, world!

	PS D:\personal\rust-the-book-practice\hello_cargo> cargo run
		Finished dev [unoptimized + debuginfo] target(s) in 0.02s
		 Running `target\debug\hello_cargo.exe`
	Hello, world!

* cargo build
* cargo run
* cargo check

> In Rust, packages of code are referred to as **crates**.
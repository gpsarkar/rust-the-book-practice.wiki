# prelude

By default, Rust has a few items defined in the standard library that it brings into the scope of every program. This set is called the prelude.

# variables

	let apples = 5; // immutable
	let mut bananas = 5; // mutable

# references

	&guess; // immutable
	&mut guess // mutable

example of mutable reference

	io::stdin().read_line(&mut guess)


# Printing Values

	println!("You guessed: {}", guess);
	println!("x = {} and y = {}", x, y);


# Crates 

https://crates.io/

![image](https://user-images.githubusercontent.com/7769925/160462783-82eb6681-fa59-4acd-8ba7-ef953cfc8795.png)

	PS D:\personal\rust-the-book-practice\guessing_game> cargo build
		Updating crates.io index
		   Fetch [==============>          ]  60.36%, (40422/110243) resolving deltas


	PS D:\personal\rust-the-book-practice\guessing_game> cargo build
		Updating crates.io index
	  Downloaded cfg-if v1.0.0
	  Downloaded rand_core v0.6.3
	  Downloaded rand_chacha v0.3.1
	  Downloaded rand v0.8.5
	  Downloaded ppv-lite86 v0.2.16
	  Downloaded getrandom v0.2.6
	  Downloaded 6 crates (182.5 KB) in 1.16s
	   Compiling cfg-if v1.0.0
	   Compiling ppv-lite86 v0.2.16
	   Compiling getrandom v0.2.6
	   Compiling rand_core v0.6.3
	   Compiling rand_chacha v0.3.1
	   Compiling rand v0.8.5
	   Compiling guessing_game v0.1.0 (D:\personal\rust-the-book-practice\guessing_game)
		Finished dev [unoptimized + debuginfo] target(s) in 42.28s
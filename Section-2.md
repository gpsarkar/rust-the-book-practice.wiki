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

# Documentation

`cargo doc --open`

	PS D:\personal\rust-the-book-practice\guessing_game> cargo doc --open
		Checking cfg-if v1.0.0
	 Documenting cfg-if v1.0.0
		Checking ppv-lite86 v0.2.16
	 Documenting ppv-lite86 v0.2.16
		Checking getrandom v0.2.6
		Checking rand_core v0.6.3
	 Documenting getrandom v0.2.6
		Checking rand_chacha v0.3.1
		Checking rand v0.8.5
	 Documenting rand_core v0.6.3
	 Documenting rand_chacha v0.3.1
	 Documenting rand v0.8.5
	 Documenting guessing_game v0.1.0 (D:\personal\rust-the-book-practice\guessing_game)
		Finished dev [unoptimized + debuginfo] target(s) in 7.00s
		 Opening D:\personal\rust-the-book-practice\guessing_game\target\doc\guessing_game\index.html
	PS D:\personal\rust-the-book-practice\guessing_game>

![image](https://user-images.githubusercontent.com/7769925/161422207-00d9e711-c590-4640-bfbf-3d824790007c.png)


# Matching

    use std::cmp::Ordering;


The Ordering type is another enum and has the variants Less, Greater, and Equal. These are the three outcomes that are possible when you compare two values.

	match guess.cmp(&secret_number) {
		Ordering::Less => println!("Too small!"),
		Ordering::Greater => println!("Too big!"),
		Ordering::Equal => println!("You win!"),
	}

A `match` expression is made up of `arms`. An arm consists of a pattern to match against, and the code that should be run if the value given to match fits that arm’s pattern.   `like switch case? `



# String to Int

    let guess: u32 = guess.trim().parse().expect("Please type a number!");

The colon (:) after guess tells Rust we’ll annotate the variable’s type.

The parse method will only work on characters that can logically be converted into numbers and so can easily cause errors. If, for example, the string contained A👍%, there would be no way to convert that to a number. 
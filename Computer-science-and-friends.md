# Computer science and friends
* http://people.skolelinux.org/pere/blog/Public_Trusted_Timestamping_services_for_everyone.html
* http://arnab.org/blog/so-i-suck-24-automating-card-games-using-opencv-and-python
* http://www.nand2tetris.org/
* https://whispersystems.org/blog/contact-discovery/
* http://thehipperelement.com/post/75476711614/ux-crash-course-31-fundamentals

* http://embeddedcomputer.nl
* http://www.luxnote-hannover.de
* http://cloudatcost.com/
* http://www.allaboutcircuits.com/

* colored man pages in bash. Put this in ~/.bashrc. See https://gist.github.com/cocoalabs/2fb7dc2199b0d4bf160364b8e557eb66
<pre>
man() {
	env \
		LESS_TERMCAP_mb=$(printf "\e[1;31m") \
		LESS_TERMCAP_md=$(printf "\e[1;31m") \
		LESS_TERMCAP_me=$(printf "\e[0m") \
		LESS_TERMCAP_se=$(printf "\e[0m") \
		LESS_TERMCAP_so=$(printf "\e[1;44;33m") \
		LESS_TERMCAP_ue=$(printf "\e[0m") \
		LESS_TERMCAP_us=$(printf "\e[1;32m") \
			man "$@"
}
</pre>
* full page screenshot in Firefox:
  * press Shift-F2 (opens GCLI)
  * screenshot filename.png --fullpage
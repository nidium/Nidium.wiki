# Nidium FAQ

**Q:** _What is the prupose of ɳidium?_

**A:** Creating high performance JavaScript applications without the browser stack.

---

**Q:** _Does ɳidium require a GPU?_

**A:** Yes

---

**Q:** _What platform ɳidium currently support?_

**A:** As of today, ɳidium runs on `linux` and `OSX`. The port to Android is still a work in progress. Windows port is in our top priority list.  
Feel free to contact us if you need information on a specific platform.

---

**Q:** _Can I use ɳidium as a kind of game-engine?_

**A:** Yes. It does an amazing job at rendering, but there is no physic-engine behind, or any 3D engine built in.

---

**Q:** _Is ɳidium a kind of browser?_

**A:** Yes & No. Nidium has similarities with a browser, but it's definitely not a browser (No HTML)

---

**Q:** _How does it compare to `node-webkit` or `electron` ?_

**A:**  ɳidium is not built on top of a browser.

---

**Q:** _How does it compare to `flash`?_

**A:** Both ɳidium and flash use vector graphics, but ɳidium is not a browser plugin. With ɳidium, you write application using JavaScript instead of ActionScript. And of course, it's open source :)

---

**Q:** _How does it compare to `openframeworks`?_

**A:** ɳidium lets you use plain JavaScript instead of C++.

---

**Q:** _Why did you make a server version?_

**A:** The core components were designed to be reused as a library.
   We needed a very fast, low latency, robust server. As the async network layer is very fast and we dogfooded ɳidium to outperform Node.js/Socket.IO. 
   This server has been tested in production environement (>810M requests / day).
   Off course, ɳidium (frontend) has the same built-in server, which can give your application amazing posibilities.

---

**Q:** _Will there be a kind of `comet` or `push` module?_

**A:** Yes! This project is build around the networklayer that was also used in the
   [APE-Project](http://ape-project.org/). You can expect some cool stuffs in a near future.

---

**Q:** _Can I use `ES6` features?_

**A:** Yes [several](https://kangax.github.io/compat-table/es6/#firefox31). Currently 
   we are focussing to add more features and modules, but we will definitely 
   extend es6 support.

---

**Q:** _Can I reuse `Node.js` modules?_

**A:** Yes & No. Nidium has support for `require()` but NodeJS API has not been ported to Nidium. So this means that any modules that use NodeJS specific API/features will not work.

---

**Q:** _Any plan to make ɳidium compatible with NodeJS API?_

**A:** Yes, but this is not _yet_ on our top priority list. 

---

**Q:** _What is this `konstrucktor.py`?_

**A:** That is a nifty tool to download dependencies, generate gyp files, and pass 
   configuration flags around.

---

**Q:** _How can I help?_

**A:** Head over our slack channel and come chat with us :)
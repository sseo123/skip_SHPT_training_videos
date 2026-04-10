# skip_SHPT_training_videos

run the below code in the console: 

setInterval(() => {
  [...document.querySelectorAll('button, a')].find(el => el.textContent.trim().includes('NEXT'))?.click()
}, 4000)


import requests
from bs4 import BeautifulSoup
import time
import datetime
def gettext(time):
	url = "http://www.chinanews.com/rss/scroll-news.xml"
	r = requests.get(url)
	r.encoding = r.apparent_encoding
	demo = r.text
	soup = BeautifulSoup(demo,"html.parser")
	items = []
	for item in soup.find_all('item'):
		feed_item = {
		'title':item.title.text,
		'link':item.link.text,
		'description':item.description.text,
		'pubdate':item.pubdate.text
		}
		items.append(feed_item)
	with open("D:\\"+time+".txt","w+",encoding = "utf-8") as f:
		for i in range(len(items)):
			f.write(items[i]["title"]+"\n")
		print("写入成功")
		f.close()
for j in range(5):
	nowTime=datetime.datetime.now().strftime('%Y_%m_%d_%H_%M_%S')
	gettext(nowTime)
	time.sleep(5)#延迟30秒

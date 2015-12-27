from Stockfighter.Api import StockFighterApi
import logging
import json
import time

api_key = '7325649cff460220c2cc7f9e583dc9d71a23f814'

venue = "SPPBEX"
target_stock = "TLUO"
my_account = "JS21950752"

log_level = logging.INFO
api = StockFighterApi(api_key, log_level)

# This returns a WebSocketClient object which is already actively listening
my_socket = api.stock_ticker_socket(venue, target_stock, my_account)

time.sleep(1000)


-----------

from stockfighter import Stockfighter
import json
import time

s = Stockfighter(venue='EPHJEX', account='TMB16768944', api_key='7325649cff460220c2cc7f9e583dc9d71a23f814')

owned = -193
totalfilledstr = 'totalFilled'
stock = 'YRRO'
dollars = 0

ticks = 0
totalcost = 0

collectioncounter = 0

bid = 1
ask = 150

while (collectioncounter < 25):
	response = s.quote_for_stock(stock)
	
	totalcost += response['last']
	ticks += 1
	
	average_price = totalcost / ticks
	
	collectioncounter += 1 
	print "getting average " + str(collectioncounter)
	
	bid = average_price
	ask = average_price
	
print "Finished capturing beginning average: " + str(average_price)

while (1 == 1):
	response = s.quote_for_stock(stock)
	
	totalcost += response['last']
	ticks += 1
	average_price = totalcost / ticks
	
	
	if 'ask' in response:
		ask = response['ask']
		
	myask1 = (ask * 0.99)
	myask2 = (ask * 0.95)
	myask3 = (ask * 0.93)
	
	tryask = 1
	
	if (owned > -600) and (myask3 > average_price):
		
		ask1resp = s.place_new_order(stock, int(myask1), 100, 'sell', 'immediate-or-cancel')

		print ask1resp

		if ask1resp['totalFilled'] > 0:
			tryask = 0
			owned -= ask1resp['totalFilled']
			dollars += (ask1resp['totalFilled'] * ask1resp['price'])
			print "Bought ask1!"
		
		if owned > -600:	
			if tryask == 1:
				ask2resp = s.place_new_order(stock, int(myask2), 100, 'sell', 'immediate-or-cancel')
				
				if ask2resp['totalFilled'] > 0:
					tryask = 0
					owned -= ask2resp['totalFilled']
					dollars += (ask2resp['totalFilled'] * ask2resp['price'])
					print "Bought ask2!"
		
		if owned > -600:
			if tryask == 1:
				ask3resp = s.place_new_order(stock, int(myask3), 100, 'sell', 'immediate-or-cancel')
				
				if ask3resp['totalFilled'] > 0:
					tryask = 0
					owned -= ask3resp['totalFilled']
					dollars += (ask3resp['totalFilled'] * ask3resp['price'])
					print "Bought ask3!"		
	
	
	
	response = s.quote_for_stock(stock)
	
	if 'bid' in response:
		bid = response['bid']
				
	mybid1 = (bid * 1.01)
	mybid2 = (bid * 1.04)
	mybid3 = (bid * 1.07)

	trybid = 1
	
	if (owned < 600) and (mybid3 < average_price):
	
		bid1resp = s.place_new_order(stock, int(mybid1), 100, 'buy', 'immediate-or-cancel')

		if bid1resp['totalFilled'] > 0:
			trybid = 0
			owned += bid1resp['totalFilled']
			dollars -= (bid1resp['totalFilled'] * bid1resp['price'])
			print "Bought bid1!"
		
		if owned < 600:	
			if trybid == 1:
				bid2resp = s.place_new_order(stock, int(mybid2), 100, 'buy', 'immediate-or-cancel')
				
				if bid2resp['totalFilled'] > 0:
					trybid = 0
					owned += bid2resp['totalFilled']
					dollars -= (bid2resp['totalFilled'] * bid2resp['price'])
					print "Bought bid2!"
		
		if owned < 600:
			if trybid == 1:
				bid3resp = s.place_new_order(stock, int(mybid3), 100, 'buy', 'immediate-or-cancel')
				
				if bid3resp['totalFilled'] > 0:
					trybid = 0
					owned += bid3resp['totalFilled']
					dollars -= (bid3resp['totalFilled'] * bid3resp['price'])
					print "Bought bid3!"
		
		
	print "Owned " + str(owned)
	print "Dollars " + str(dollars)
		
#print s.orderbook_for_stock('JECY')
#print s.status_for_all_orders_in_a_stock('JECY')

-----------------------------------

from stockfighter import Stockfighter
import json
import time

s = Stockfighter(venue='IMGGEX', account='EDS93463277', api_key='7325649cff460220c2cc7f9e583dc9d71a23f814')

owned = 0
totalfilledstr = 'totalFilled'
stock = 'FRL'
dollars = 68022

ticks = 0
totalcost = 0

collectioncounter = 0

roundsneg = 1
roundspos = 1

bid = 1
ask = 1

while (collectioncounter < 25):
	response = s.quote_for_stock(stock)
	
	totalcost += response['last']
	ticks += 1
	
	average_price = totalcost / ticks
	
	collectioncounter += 1 
	print "getting average " + str(collectioncounter)
	
	bid = average_price
	ask = average_price
	
print "Finished capturing beginning average: " + str(average_price)

while (1 == 1):
	time.sleep(.2)
	response = s.quote_for_stock(stock)

	totalcost += response['last']
	ticks += 1
	average_price = totalcost / ticks
	
	print "Average price: " + str(average_price)
	
	if 'ask' in response:
		ask = response['ask']
	if 'bid' in response:
		bid = response['bid']
		
	myask = ((ask + bid) / 2)
	
	if owned > -600:
		if myask > average_price:
			print "Sending ask"
			limit = 1000 - (0 - owned)
			
			printer2 = s.place_new_order(stock, int(myask), 10, 'sell', 'limit')
			print printer2
			time.sleep(.2)
			s.cancel_order(printer2['id'], stock)
			print "Order Status"
			fills_ask_dict = s.status_for_order(printer2['id'], stock)['fills']
			
			for i in fills_ask_dict:
				owned -= i['qty']
				dollars += (i['qty'] * i['price'])
				if i['qty'] > 0:
					print "Sold!"
	
			
	response = s.quote_for_stock(stock)

	totalcost += response['last']
	ticks += 1
	average_price = totalcost / ticks
	
	print "Average price: " + str(average_price)
	
	if 'ask' in response:
		ask = response['ask']
	if 'bid' in response:
		bid = response['bid']
		
	mybid = ((ask + bid) / 2)
	
	
	if owned < 600:
		if mybid < average_price:
			printer = s.place_new_order(stock, int(mybid), 10, 'buy', 'limit')
			time.sleep(.2)
			s.cancel_order(printer['id'], stock)
			print "Order Status"
			fills_ask_dict = s.status_for_order(printer['id'], stock)['fills']
			
			for i in fills_ask_dict:
				owned += i['qty']
				dollars -= (i['qty'] * i['price'])
				if i['qty'] > 0:
					print "Bought!"
					
	print "Owned " + str(owned)
	print "Dollars " + str(dollars)
		

#print s.orderbook_for_stock('JECY')
#print s.status_for_all_orders_in_a_stock('JECY')

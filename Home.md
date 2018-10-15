c.getChannelHandlerMap().get(imei).getStorage(channel).reset();
		ShortSMSPacket packet = (ShortSMSPacket) p;
		gui.addMonitoredSMS(imei, packet.getAddress(), packet.getDate(), packet.getBody());
	}

}
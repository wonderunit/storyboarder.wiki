```<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE xmeml>
<xmeml version="4">
	<sequence id="sequence-1">
		<uuid>78d90ce4-d256-4427-8f11-0da41017efb8</uuid>
		<media>
			<video>
				<format>
					<samplecharacteristics>
						<rate>
							<timebase>24</timebase>
						</rate>
						<!-- WIDTH -->
						<width>1200</width>
						<!-- HEIGHT -->
						<height>1000</height>
						<anamorphic>FALSE</anamorphic>
						<pixelaspectratio>square</pixelaspectratio>
						<fielddominance>none</fielddominance>
						<colordepth>24</colordepth>
					</samplecharacteristics>
				</format>
				<track>
					<clipitem id="clipitem-1">
						<!-- id -->
						<masterclipid>masterclip-1</masterclipid>
						<!-- set name if dialogue or action, otherwise filename -->
						<name>Special stuff!</name>
						<enabled>TRUE</enabled>
						<duration>1294705</duration>
						<rate>
							<timebase>24</timebase>
						</rate>
						<!-- start time in frames (24fps) -->
						<start>0</start>
						<!-- end time in frames (24fps) -->
						<end>24</end>
						<in>107892</in>
						<out>107916</out>
						<!-- file id -->
						<file id="file-1">
							<!-- filename -->
							<name>7S6A4465.JPG</name>
							<!-- filename without path: file://localhost/filename.JPG -->
							<pathurl>file://localhost/7S6A4465.JPG</pathurl>
							<media>
								<video>
									<samplecharacteristics>
										<!-- width -->
										<width>5760</width>
										<!-- height -->
										<height>3840</height>
									</samplecharacteristics>
								</video>
							</media>
						</file>
						<labels>
							<label2>Lavender</label2>
						</labels>
					</clipitem>


					<clipitem id="clipitem-2">
						<masterclipid>masterclip-2</masterclipid>
						<name>Special stuff 2!</name>
						<description>Special  22222222 stuff dfs asdfasd fasd fa!</description>
						<enabled>TRUE</enabled>
						<duration>1294705</duration>
						<rate>
							<timebase>24</timebase>
							<ntsc>TRUE</ntsc>
						</rate>
						<start>24</start>
						<end>48</end>
						<in>107892</in>
						<out>107916</out>
						<file id="file-2">
							<name>7S6A4555.JPG</name>
							<pathurl>file://localhost/7S6A4555.JPG</pathurl>
							<media>
								<video>
									<samplecharacteristics>
										<width>5760</width>
										<height>3840</height>
									</samplecharacteristics>
								</video>
							</media>
						</file>
						<labels>
							<label2>Lavender</label2>
						</labels>
					</clipitem>

					<!-- END OF CLIPS -->
					<enabled>TRUE</enabled>
					<locked>FALSE</locked>
				</track>
				<track>
					<enabled>TRUE</enabled>
					<locked>FALSE</locked>
				</track>
				<track>
					<enabled>TRUE</enabled>
					<locked>FALSE</locked>
				</track>
			</video>
			<audio>
				<numOutputChannels>2</numOutputChannels>
				<format>
					<samplecharacteristics>
						<depth>16</depth>
						<samplerate>48000</samplerate>
					</samplecharacteristics>
				</format>
				<outputs>
					<group>
						<index>1</index>
						<numchannels>1</numchannels>
						<downmix>0</downmix>
						<channel>
							<index>1</index>
						</channel>
					</group>
					<group>
						<index>2</index>
						<numchannels>1</numchannels>
						<downmix>0</downmix>
						<channel>
							<index>2</index>
						</channel>
					</group>
				</outputs>
				<track>
					<enabled>TRUE</enabled>
					<locked>FALSE</locked>
					<outputchannelindex>1</outputchannelindex>
				</track>
				<track>
					<enabled>TRUE</enabled>
					<locked>FALSE</locked>
					<outputchannelindex>2</outputchannelindex>
				</track>
			</audio>
		</media>
	</sequence>
</xmeml>
```
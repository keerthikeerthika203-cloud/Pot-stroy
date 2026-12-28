# Pot-stroy
npx create-video@latest pot-story
cd pot-story
npm install
import React from 'react';
import {Composition} from 'remotion';
import {PotStory} from './PotStory';

export const RemotionRoot: React.FC = () => {
  return (
    <Composition
      id="PotStory"
      component={PotStory}
      durationInFrames={450}
      fps={30}
      width={960}
      height={540}
    />
  );
};
import React from 'react';
import {AbsoluteFill, interpolate, useCurrentFrame, Sequence} from 'remotion';

const SKIN = '#c68642';
const HAIR = '#1a0f0a';
const SILK = '#c2185b';
const GOLD = '#ffc107';
const CLAY = '#b5532e';
const CLAY_DARK = '#8c3d1f';

// ---------- Girl ----------
const Girl: React.FC<{frame: number; talking: boolean}> = ({frame, talking}) => {
  const bob = Math.sin(frame / 4) * 4;
  const mouthOpen = talking ? Math.abs(Math.sin(frame / 3)) * 6 + 2 : 3;
  const blink = frame % 90 < 4 ? 0.1 : 1;
  return (
    <g transform={`translate(0, ${bob})`}>
      {/* braid */}
      <path d="M-8 -95 Q-40 -40 -30 40 Q-28 70 -34 90" stroke={HAIR} strokeWidth="14" fill="none" strokeLinecap="round" />
      {/* jasmine flowers on braid */}
      {[-60, -30, 0, 30, 60].map((y, i) => (
        <circle key={i} cx={-30 - (i % 2) * 3} cy={y} r="5" fill="#fff" />
      ))}
      {/* silk skirt and blouse */}
      <path d="M-40 0 L40 0 L65 130 L-65 130 Z" fill={SILK} />
      <path d="M-65 118 L65 118 L65 130 L-65 130 Z" fill={GOLD} />
      <rect x="-30" y="-45" width="60" height="50" rx="10" fill="#2e7d32" />
      {/* legs */}
      <rect x="-22" y="130" width="12" height="30" fill={SKIN} />
      <rect x="10" y="130" width="12" height="30" fill={SKIN} />
      {/* neck and head */}
      <rect x="-8" y="-60" width="16" height="18" fill={SKIN} />
      <circle cx="0" cy="-85" r="34" fill={SKIN} />
      {/* hair top */}
      <path d="M-36 -88 Q0 -135 36 -88 Q10 -105 -36 -88 Z" fill={HAIR} />
      {/* bridal maang tikka and jewellery */}
      <line x1="0" y1="-118" x2="0" y2="-100" stroke={GOLD} strokeWidth="2" />
      <circle cx="0" cy="-98" r="5" fill={GOLD} />
      <circle cx="-34" cy="-78" r="5" fill={GOLD} />
      <circle cx="34" cy="-78" r="5" fill={GOLD} />
      <path d="M-22 -48 Q0 -30 22 -48" stroke={GOLD} strokeWidth="5" fill="none" />
      {/* face */}
      <ellipse cx="-12" cy="-86" rx="4" ry={5 * blink} fill="#222" />
      <ellipse cx="12" cy="-86" rx="4" ry={5 * blink} fill="#222" />
      <circle cx="0" cy="-80" r="2.5" fill="#d00" />
      <circle cx="-20" cy="-72" r="6" fill="#ff8a80" opacity="0.6" />
      <circle cx="20" cy="-72" r="6" fill="#ff8a80" opacity="0.6" />
      <ellipse cx="0" cy="-66" rx="7" ry={mouthOpen / 2 + 1} fill="#8b1a1a" />
    </g>
  );
};

// ---------- Pot ----------
const Pot: React.FC<{cracked?: boolean; frame: number; talking: boolean; mood: 'happy' | 'sad' | 'smile'}> = ({cracked, frame, talking, mood}) => {
  const wobble = Math.sin(frame / 6) * 2;
  const mouth = talking ? Math.abs(Math.sin(frame / 3)) * 6 + 2 : 2;
  return (
    <g transform={`rotate(${wobble})`}>
      <path d="M-18 -30 L18 -30 L22 -22 Q55 0 40 45 Q30 70 0 70 Q-30 70 -40 45 Q-55 0 -22 -22 Z" fill={CLAY} stroke={CLAY_DARK} strokeWidth="3" />
      <rect x="-22" y="-36" width="44" height="8" rx="4" fill={CLAY_DARK} />
      {cracked && (
        <path d="M10 -22 L2 -5 L14 8 L4 25 L12 40" stroke="#3b1a0c" strokeWidth="3" fill="none" />
      )}
      {/* face */}
      <circle cx="-12" cy="10" r="4" fill="#fff" />
      <circle cx="12" cy="10" r="4" fill="#fff" />
      <circle cx="-12" cy="10" r="2" fill="#222" />
      <circle cx="12" cy="10" r="2" fill="#222" />
      {mood === 'sad' ? (
        <path d="M-8 32 Q0 24 8 32" stroke="#222" strokeWidth="3" fill="none" />
      ) : (
        <ellipse cx="0" cy="28" rx="8" ry={mouth / 2 + 2} fill="#4a1a0a" />
      )}
    </g>
  );
};

// ---------- Subtitle ----------
const Subtitle: React.FC<{text: string; who: string}> = ({text, who}) => (
  <div style={{position: 'absolute', bottom: 20, width: '100%', textAlign: 'center'}}>
    <span style={{background: 'rgba(0,0,0,0.65)', color: '#fff', padding: '8px 18px', borderRadius: 10, fontSize: 28, fontFamily: 'sans-serif'}}>
      <b style={{color: GOLD}}>{who}: </b>{text}
    </span>
  </div>
);

// ---------- Main scene ----------
export const PotStory: React.FC = () => {
  const frame = useCurrentFrame();

  // Girl walks left to right across 0..450
  const girlX = interpolate(frame, [0, 150, 450], [-120, 300, 480], {extrapolateRight: 'clamp'});

  // Camera: wide, then zoom to pots, then zoom to girl
  const scale = interpolate(frame, [0, 120, 160, 300, 340, 450], [1, 1, 2.4, 2.4, 2.0, 1.6], {extrapolateRight: 'clamp'});
  const camX = interpolate(frame, [0, 120, 160, 300, 340, 450], [0, 0, -360, -360, -330, -300], {extrapolateRight: 'clamp'});
  const camY = interpolate(frame, [0, 120, 160, 300, 340, 450], [0, 0, -280, -280, -120, -120], {extrapolateRight: 'clamp'});

  const bgShift = interpolate(frame, [0, 450], [0, -150]);

  const potTalking1 = frame >= 160 && frame < 215;
  const potTalking2 = frame >= 215 && frame < 260;
  const potTalking3 = frame >= 260 && frame < 300;
  const girlTalking = frame >= 340 && frame < 440;

  let sub: {who: string; text: string} | null = null;
  if (frame >= 160 && frame < 215) sub = {who: 'Good Pot', text: 'Hey cracky, you are leaking again!'};
  else if (frame >= 215 && frame < 260) sub = {who: 'Cracked Pot', text: 'Sigh... I am broken. I am useless.'};
  else if (frame >= 260 && frame < 300) sub = {who: 'Good Pot', text: 'Ha ha, I carry full water, you carry half!'};
  else if (frame >= 340 && frame < 395) sub = {who: 'Girl', text: 'Don\'t feel bad, little pot.'};
  else if (frame >= 395 && frame < 450) sub = {who: 'Girl', text: 'Your crack watered the flowers all along the path.'};

  return (
    <AbsoluteFill style={{background: 'linear-gradient(#87ceeb, #fff3c4)', overflow: 'hidden'}}>
      <div style={{position: 'absolute', inset: 0, transform: `scale(${scale}) translate(${camX / scale}px, ${camY / scale}px)`, transformOrigin: '0 0'}}>
        <svg width="960" height="540" viewBox="0 0 960 540">
          {/* sun */}
          <circle cx="800" cy="90" r="50" fill="#ffeb3b" />
          {/* hills */}
          <g transform={`translate(${bgShift}, 0)`}>
            <path d="M-100 380 Q150 250 400 380 Q650 260 1000 380 L1000 540 L-100 540 Z" fill="#8bc34a" />
          </g>
          {/* ground */}
          <rect x="0" y="420" width="960" height="120" fill="#6d4c2f" />
          {/* flowers grow along path as pot leaks */}
          {[300, 360, 420, 480, 540, 600, 660].map((x, i) => {
            const grow = interpolate(frame, [260 + i * 20, 300 + i * 20], [0, 1], {extrapolateLeft: 'clamp', extrapolateRight: 'clamp'});
            return (
              <g key={i} transform={`translate(${x}, 425) scale(${grow})`}>
                <line x1="0" y1="0" x2="0" y2="-28" stroke="#2e7d32" strokeWidth="4" />
                <circle cx="0" cy="-32" r="9" fill={i % 2 ? '#ff4081' : '#ffeb3b'} />
              </g>
            );
          })}
          {/* water drops from cracked pot */}
          {frame > 100 && [0, 1, 2].map((d) => (
            <circle key={d} cx={girlX + 90} cy={290 + ((frame * 4 + d * 40) % 130)} r="4" fill="#4fc3f7" />
          ))}
          {/* girl with two pots on a shoulder pole */}
          <g transform={`translate(${girlX}, 290)`}>
            <Girl frame={frame} talking={girlTalking} />
            <line x1="-90" y1="-40" x2="90" y2="-40" stroke="#5d4037" strokeWidth="6" />
            <g transform="translate(-80, 10) scale(0.8)">
              <Pot frame={frame} talking={potTalking1 || potTalking3} mood="happy" />
            </g>
            <g transform="translate(80, 10) scale(0.8)">
              <Pot cracked frame={frame} talking={potTalking2} mood={frame < 260 ? 'sad' : 'smile'} />
            </g>
          </g>
        </svg>
      </div>
      {sub && <Subtitle who={sub.who} text={sub.text} />}
    </AbsoluteFill>
  );
};
npm run dev
npx remotion render PotStory out/pot-story.mp4
